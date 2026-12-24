# Captain America: Sentinel of Liberty 1.0.2 — offline APK with Android 14–17 compatibility fixes

Download the APK from the [v1.0.2-a16fix release](../../releases/tag/v1.0.2-a16fix).

Unofficial compatibility rebuild of the **Captain America: Sentinel of Liberty** offline-patched APK (original offline patch by the notaspider archive). Built for 32-bit-capable Android devices on Android 14–17 that hit the legacy-Unity proxy-loader launch failure (tested target: Galaxy A16 5G).

- Source: https://archive.notaspider.dev/details/captain-america-sentinel-of-liberty-offline
- Package `com.marvel.capinstaller`, version 1.0.2 (103), minSdk 7, targetSdk 12
- Engine: Unity 3.4.0f5 (Mono backend), `armeabi-v7a` only (32-bit ARM)
- Output: `CaptainAmericaSentinelOfLiberty-1.0.2-offline-a16fix.apk` — 332,358,730 bytes
- SHA-256: `184cf46896ea35a1f41a3cc70b6d897567e616e70179542db1248e27691408f1`

## Root cause of the Android 14–17 failure

This APK loads its real Unity/Mono engines through tiny **proxy-loader stubs** (`lib/armeabi-v7a/libunity.so` + `libmono.so`, ~56/98 KB) that unpack the real engines from `assets/libs/` at runtime using an embedded copy of the old AOSP linker. That linker code checks the `mmap()` return value with a **signed** comparison (`cmp r0,#0; blt`), so any valid mapping at an address ≥ `0x80000000` — which is what modern 32-bit Android returns (top-down mmap) — is misread as failure:

```
ERROR: OOPS: ... cannot map library '...'. no vspace available.
Bad JNI version returned from JNI_OnLoad in "libunity.so": 0
```

## Changes vs. the original offline APK

- `lib/armeabi-v7a/libunity.so` and `lib/armeabi-v7a/libmono.so` (the two stubs only): **12 ARM instruction words patched** — 3 sites per stub changed from `cmp rX,#0; blt` to `cmn rX,#1; beq`, so only `MAP_FAILED` (-1) counts as an mmap failure.
- Everything else is byte-identical to the source offline APK: `AndroidManifest.xml`, `classes.dex`, `resources.arsc`, all level bundles/videos/icons, and the real engine libraries in `assets/libs/armeabi-v7a/` (`libunity.so` 6,293,104 B, `libmono.so` 3,743,184 B).
- targetSdk kept at 12 (required: the stubs have text relocations and need the legacy SELinux app domain). Re-signed (v1/v2/v3, debug key) and zip-aligned.

See [ANALYSIS.md](ANALYSIS.md) in the release assets for the full patch table, compatibility analysis (DT_HASH/soinfo/SELinux), verification details, and troubleshooting.

## Install

Requires a 32-bit-capable phone (`armeabi-v7a`), Android 5.0+. Not for 64-bit-only phones. Because targetSdk is 12, Android 14+ blocks normal installs (`INSTALL_FAILED_DEPRECATED_SDK_VERSION`) — use one of:

**Without a computer (Shizuku route):**
1. Copy the APK to the phone (USB/MTP, Bluetooth, cloud, or a local HTTP server).
2. Install **Shizuku** and start it via Developer options → Wireless debugging (no PC needed; restart Shizuku after reboots).
3. Install **Install with Options** (github.com/zacharee/InstallWithOptions), grant Shizuku access, select the APK, enable **Bypass Low Target SDK Block**, install.

**With adb:**
```
adb uninstall com.marvel.capinstaller   # old install has a different signature
adb install --bypass-low-target-sdk-block CaptainAmericaSentinelOfLiberty-1.0.2-offline-a16fix.apk
```

Notes:
- Uninstall any existing install first (re-signed with a different key; app data is erased).
- Disable Samsung Auto Blocker if sideloading is blocked (Settings → Security and privacy → Auto Blocker).
- On first launch Android shows a one-time "built for an older version of Android" dialog (launch gate, targetSdk 28) — tap through it.
- Expected success logcat: `D/proxy: Added shared lib /assets/libs/armeabi-v7a/libmono.so 0x...` and `...libunity.so 0x...`, with no `no vspace available`.

## Checksums

- Original offline APK: `56c4600b2fb3f5a333e09e133a982fd3b6f3c37a56b9ee4123f30dba05833f2e`
- This build: `184cf46896ea35a1f41a3cc70b6d897567e616e70179542db1248e27691408f1`

## Notes

- Not tested on physical hardware by the builder. If it fails, capture `adb logcat -b crash -d` and the full logcat around launch, plus `getprop ro.product.cpu.abilist32`.
- Original game © Marvel; offline patch by the notaspider archive. Preservation build only.
