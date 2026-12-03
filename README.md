# ps5-linux

Everything needed to run Linux on a PS5, in one place: the loader, the kernel
patches and the image builder.

Covers **13.60 on PS5 Pro (Viola)**, **9.60 on Oberon** (devkit and retail), and
8.x through 13.x on the base console.

```text
loader/    payload that defeats the hypervisor and boots a kernel
patches/   kernel patch set and configuration
image/     builds bootable disk images for the supported distros
```

Each directory is the full upstream tree, imported with `git subtree`, so
`git subtree pull` keeps them in sync. History for each lives in its own repo:

- https://github.com/soniciso1/ps5-linux-loader
- https://github.com/soniciso1/ps5-linux-patches
- https://github.com/soniciso1/ps5-linux-image

## Firmware

Base PS5, with M.2 support:

```text
7.00  7.01  7.20  7.40  7.60  7.61
8.00  8.20  8.40  8.60
9.00  9.20  9.40  9.60
11.60  (KASLR required: do not pass nokaslr, mem= or memmap=)
13.00 13.20 13.60
```

PS5 Pro:

```text
13.60
```

## What 13.60 Pro needs

Three things had to be fixed for the Pro.

**DDR5 as usable RAM.** The Pro's DDR5 sits above the GDDR6 window. Upstream
reserves all of `0x47f300000-0x8e0000000`, so the console reports 15.47 GiB, the
same as a base PS5. Only the hypervisor carveout at
`0x8e0000000-0x8e2000000` has to stay reserved:

```text
0x880000000-0x8e0000000   RAM       1.5 GiB
0x8e0000000-0x8e2000000   reserved  (HV)
0x8e2000000-0x900000000   RAM       0.5 GiB
```

The Pro then reports **17.44 GiB**. The carveout is located from the EFI memory
map at runtime rather than assumed.

**GPU firmware.** The loader dumps the eight `viola_*.bin` blobs next to the
initrd and appends them to the in-memory initrd as a newc archive. amdgpu is a
module and loads after `switch_root`, so without this it never sees the firmware
and falls back to Cyan Skillfish at 36 CUs instead of 60.

**Bluetooth.** The Pro's MediaTek `0e8d:3605` is not in upstream's patch set at
all. `patches/ps5-pro-fixes/0003`, `0005` and `0006` add it.

## What 9.60 needs

8.x and 9.x had no support. The additions:

- Offset tables for 8.00, 8.20, 8.40, 8.60, 9.00, 9.20, 9.40 and 9.60.
- `PS5_FW_IS_11XX` widened so 8.x/9.x route through `hv_defeat_1160`.
- The 8xx/9xx `#PF` stub. The FACS sentinel is `&global - 8`; the mangled pointer
  on resume is canonical user space, so the fault arrives as vector 14. Vector 14
  carries a CR2-gated stub that forwards to the original handler when CR2 does
  not match. A bare gadget catches ordinary page faults in the pre-suspend window
  and powers the console off right after arming.
- `shellcode_kernel_89`, the wake blob for 8.x/9.x: display tables 0800-0960,
  `0x8000` code cave limit, dispatcher skips slots with `ktext_offset` 0.
- Per-family cave capacity: `0x8000` for 8/9, `0x5000` for 10/11.
- Raw firmware gates for every 8.x/9.x build, checked before any write.

Retail and devkit both work. `get_kit_type()` separates them and the e820
branches on it: `KIT_RETAIL` gets `0x470000000-0x47f300000` as RAM (16 GB),
`KIT_DEVKIT` gets `0x470000000-0x87f300000` (32 GB). HV placement is the regular
`0x62800000` for both.

There is one 9.60 firmware. The retail PUP and the devkit dump are the same
`x86_kernel.elf` and `hypervisor.elf` byte for byte, so one table covers both.
Only `secure_kernel` differs and the loader never reads it.

## Building the loader

```bash
cd loader
make
```

Output is `bin/ps5-linux-loader.elf`. Current build:

```text
0557cd9bef5492891ea5b17229e59164cb60456b1e12aeecad498185e0fe7674
```

Copy it to a USB stick and load it with your exploit of choice.

## Building an image

Needs Docker.

```bash
cd image
./build_image.sh --distro ubuntu2604
```

Useful flags:

```text
--img-size <MB>        disk size, default 12000
--boot-part-size <MB>  ESP size, default 500
--patches-ref <ref>    kernel patch tag, default kernel-7.3.3-0f615dc
--patches-dir <path>   use a local patches checkout instead of cloning
--kernel <path>        use a local kernel tree
--kernel-only          build and package the kernel, then exit
--clean                discard cached build artifacts
```

The result lands in `image/_releases/` and is written to USB with any imaging
tool.

Distros: `ubuntu2604`, `arch`, `cachyos`, `fedora`, `proxmox`, `debian`,
`debian13`, `bazzite`, `bazzite-deck`. `--distro all` builds ubuntu2604, arch
and cachyos.

### First boot

The image ships **no default user and no default password**. `first-boot-setup`
asks for both on the first start, on whichever console the stick is plugged into.
Both gettys are enabled, so one image works on a base PS5 and a Pro.

## Kernel

The Pro fixes are in `patches/ps5-pro-fixes/`:

```text
0001  salina xhci burst       stops Bluetooth dying when the poller falls behind
0002  gpu reset guard         keeps the full GPU reset off; it takes the display down
0003  bluetooth pro           MediaTek 0e8d:3605 on the Pro
0004  salina xhci keep d0     keeps the controller out of D3
0005  btmtk pro always dl     firmware download on every power on
0006  btusb viola windex      correct wIndex for the Pro's interface layout
0007  display allow modes     non-stock modes, 75 Hz fix
```

Applied by `image/build_image.sh` for every distro on both the fresh-clone and
cached-kernel paths. Idempotent: a patch already in the tree is skipped.

The default kernel ref is `kernel-7.3.3-0f615dc`, built from
https://github.com/ps5-linux/ps5-linux-patches/releases. The Pro fixes are
written against 7.2.3 and are applied as loose patches on top; they have not
been folded into a 7.3.3 `linux.patch` yet.

## Releases

This repo publishes:

- the built loader ELF
- kernel packages (`.deb`, `.rpm`, `.pkg.tar.zst`)
- disk images

Images over 2 GB are split, because that is GitHub's per-asset limit.

## Status

```text
13.60 Pro     boots, 17.44 GiB, Viola GPU firmware, Bluetooth working
9.60 devkit   boots to Linux with video
9.60 retail   offsets and RAM in place, not yet run on hardware
8.x           offsets in place, not yet run on hardware
```

## Credits

Upstream is https://github.com/ps5-linux. The Pro kernel fixes in
`patches/ps5-pro-fixes/` were curated from
[VivaLaVent/ps5-bazzite-deck](https://github.com/VivaLaVent/ps5-bazzite-deck).
