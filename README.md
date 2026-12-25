# Captain America: Sentinel of Liberty 1.0.2 — offline APK with Android 14–17 compatibility fixes

Download the APK from the [v1.0.2-a16fix2 release](../../releases/tag/v1.0.2-a16fix2).

> **Update (a16fix2):** the first build (`v1.0.2-a16fix`) got past the original signed-`mmap` check but
> crashed on Android 13 with `SIGSEGV/SEGV_ACCERR` at `ea2065dc`. Root cause: the old proxy loader
> computed its address-space reservation as `max_end - min_vaddr` but placed segments at
> `base + p_vaddr`; for real `libmono.so` (`p_vaddr` starts at `0x8000`) the reservation was `0x8000`
> bytes too short, so the loader's `MAP_FIXED` `.bss` extension ran past the reservation and
> overwrote the first 32 KiB of the adjacent proxy stub — including its PLT. The next PLT call
> (`free@plt`) faulted with execute permission denied. `a16fix2` fixes that reservation size and also
> adds the `STT_GNU_IFUNC` resolver handling the old linker lacks (Android 10+ bionic exports
> `memset`/`memcpy`/etc. as IFUNCs, which would otherwise be the next crash). See `ANALYSIS.md`.

Unofficial compatibility rebuild of the **Captain America: Sentinel of Liberty** offline-patched APK (original offline patch by the notaspider archive). Built for 32-bit-capable Android devices on Android 14–17 (tested target: Galaxy A16 5G).

- Source: https://archive.notaspider.dev/details/captain-america-sentinel-of-liberty-offline
- Package `com.marvel.capinstaller`, version 1.0.2 (103), minSdk 7, targetSdk 12
- Engine: Unity 3.4.0f5 (Mono backend), `armeabi-v7a` only (32-bit ARM)
- Output: `CaptainAmericaSentinelOfLiberty-1.0.2-offline-a16fix2.apk` — 332,358,730 bytes
- SHA-256: `2b0c5a19f3c4e7015d813c5f25974ef5339752e6434557be5b9318f44e0594b3`

## Why the old launch failed (and what a16fix2 fixes)

The APK loads its real Unity/Mono engines through tiny **proxy-loader stubs** (`lib/armeabi-v7a/libunity.so` + `libmono.so`) that unpack the real engines from `assets/libs/` at runtime using an embedded copy of the old AOSP linker. Three loader bugs matter on modern Android:

1. **Signed `mmap()` pointer check (fixed in a16fix and kept here).** `cmp r0,#0; blt` treats every valid mapping at address ≥ `0x80000000` as failure (`ERROR: OOPS: ... no vspace available`). Patched to `cmn r0,#1; beq` (only `MAP_FAILED`).
2. **Reservation `0x8000` bytes too short for real `libmono.so` (fixed in a16fix2).** The loader reserved `round_up(max_end) - round_down(min_vaddr)` bytes (0x3b2000 for libmono) but placed segments at `base + p_vaddr` where `base = reservation + 0x1000`. Its later `mmap(MAP_FIXED, PROT_READ|PROT_WRITE)` for the `.bss` tail (at `base+0x39a000`, length 0x1f618, rounded to `base+0x3ba000`) extended 0x8000 past the reservation and overwrote the adjacent proxy stub mapped immediately above it — erasing the stub's PLT. The first `free@plt` call (closing the APK archive) jumped into the replaced, non-executable page and died with `SEGV_ACCERR`. Patched `rsb r1,r6,r10` → `mov r1,r10`, so the reservation is `round_up(max_end)` and covers the complete image.
3. **Missing `STT_GNU_IFUNC` handling for imported symbols (fixed in a16fix2).** On Android 10+, bionic libc exports `memset`, `memcpy`, `memmove`, `strcpy`, `strcat`, `strcmp`, `strlen` as GNU indirect functions (type 10). The old loader wrote `load_bias + st_value` (the resolver address) into the engine GOT without calling the resolver. A new 52-byte ARM shim detects `st_info & 0xf == 10` and calls the resolver with `hwcap=0` during relocation.

## Changes vs. the original offline APK

- `lib/armeabi-v7a/libunity.so` and `lib/armeabi-v7a/libmono.so` (the two stubs only):
  - original 6-word signed-`mmap`/`mprotect` check fix (per stub, 3 sites: `cmp rX,#0; blt` → `cmn rX,#1; beq`);
  - one-word reservation size fix (`0x31dc` / `0xbf14`: `rsb r1,r6,r10` → `mov r1,r10`);
  - IFUNC resolver hook + 52-byte shim in unused executable rodata (`0x2438`→cave `0xb63c` in libunity; `0xb170`→cave `0x15484` in libmono).
  - Patched stub SHA-256: libunity `769e7fc27ab20b0f28920f6d674a527b4e2320dbc4b0b5aeeb6008983e1e5878`, libmono `a8c5e397e2805754ca5bc9203f56ac2210871296c765673c0d2d995b87b1267a`.
- Everything else is byte-identical to the source offline APK: `AndroidManifest.xml`, `classes.dex`, `resources.arsc`, all 24 level bundles / 5 cutscene videos / icons, and the real engine libraries in `assets/libs/armeabi-v7a/` (`libunity.so` 6,293,104 B, `libmono.so` 3,743,184 B).
- targetSdk kept at 12 (required: the stubs have text relocations and need the legacy SELinux app domain). Re-signed (v1/v2/v3, debug key) and zip-aligned.

Full crash analysis, patch offsets, compatibility notes (DT_HASH/soinfo/SELinux), verification and troubleshooting: see **ANALYSIS.md** in the release assets.

## Install

Requires a 32-bit-capable phone (`armeabi-v7a`), Android 5.0+. Not for 64-bit-only phones. Because targetSdk is 12, Android 14+ blocks normal installs (`INSTALL_FAILED_DEPRECATED_SDK_VERSION`) — use one of:

**Without a computer (Shizuku route):**
1. Copy the APK to the phone (USB/MTP, Bluetooth, cloud, or a local HTTP server).
2. Install **Shizuku** and start it via Developer options → Wireless debugging (no PC needed; restart Shizuku after reboots).
3. Install **Install with Options** (github.com/zacharee/InstallWithOptions), grant Shizuku access, select the APK, enable **Bypass Low Target SDK Block**, install.

**With adb:**
```
adb uninstall com.marvel.capinstaller   # old install has a different signature
adb install --bypass-low-target-sdk-block CaptainAmericaSentinelOfLiberty-1.0.2-offline-a16fix2.apk
```

Notes:
- Uninstall any existing install first (re-signed with a different key; app data is erased).
- Disable Samsung Auto Blocker if sideloading is blocked (Settings → Security and privacy → Auto Blocker).
- On first launch Android shows a one-time "built for an older version of Android" dialog (launch gate, targetSdk 28) — tap through it.
- Expected success logcat: `D/proxy: Added shared lib /assets/libs/armeabi-v7a/libmono.so 0x...` and `...libunity.so 0x...`, with no `no vspace available` or `SIGSEGV`.

## Checksums

- Original offline APK: `56c4600b2fb3f5a333e09e133a982fd3b6f3c37a56b9ee4123f30dba05833f2e`
- This build (`a16fix2`): `2b0c5a19f3c4e7015d813c5f25974ef5339752e6434557be5b9318f44e0594b3`
- Superseded crashing build (`a16fix`): `184cf46896ea35a1f41a3cc70b6d897567e616e70179542db1248e27691408f1`

## Notes

- Not tested on physical hardware by the builder; verified statically and the IFUNC shim was executed in a Unicorn ARM emulator. If it fails, capture `adb logcat -b crash -d` and the full logcat around launch, plus `getprop ro.product.cpu.abilist32`.
- Original game © Marvel; offline patch by the notaspider archive. Preservation build only.
