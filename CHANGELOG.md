# ProjectAshes changelog (alioth)

AOSPA 13 (topaz) based ROM for the Xiaomi Poco F3 / Redmi K40 (`alioth`).

Everything below is what actually changed **in this tree**, in the order it landed.
Sources are credited with an `Adapted-from` link where the code came from another ROM.

---

## 0.1 — 2026-11-26

### ROM identity

- Renamed the build output to
  `ProjectAshes-<device>-<buildtype>-<version>-<GMS|VANILLA>-<timestamp>.zip`
  (`vendor/aospa` `version.mk` + `build.sh`, `ROM_NAME`, timestamped `BUILD_DATE`).

### Display / UI

- **AOD on charging only** — new `doze_on_charge` secure setting, switch under
  Settings → Security → Lock screen. (`fwb` + `Settings`)
- **Always-on display refresh rate** — `config_aodMaxRefreshRate`, applied while dozing.
  Upstream commit referenced the resource but never declared or used the field; fixed here.
- **Immersive Navigation** — hide the gesture pill and nav bar padding. (`fwb` + `Settings`)
- **Advanced reboot** — power menu reboot toggle. (`fwb` + `Settings`)
- **Network traffic** — status bar speed indicator with auto-hide threshold. (`fwb` SystemUI + `Settings`)
- **VoLTE / VoWiFi** status bar icon, improved mobile + Wi-Fi activity indicators,
  mobile data type icon scaling, daily data usage in the QS footer.
- **4G instead of LTE** and **data-disabled icon** toggles (Network & internet).
- **NFC** QS tile, legacy Wi-Fi/cellular QS tiles, Fluent-style ripple,
  monet notification background on heads-up, notification `monet` chroma fix.
- **Incall vibration options** (connect / waiting / disconnect). (`fwb` + `Settings` + `Telecomm`)
- **Battery saver** no longer force-lowers refresh rate (toggle).
- **Power off alarm** notification, strict standby policy, PIP fixes, unlinked ringer streams.
- **Per-app volume** — volume dialog gets an App Volume panel with a per-app
  slider (`frameworks/av` audio flinger + `fwb` + `Settings`).
- **Hotspot toggle** in the QS internet dialog, with connected-device summary.
- **Ignore window secure flags** — allows screenshots/screen recording in apps that
  set `FLAG_SECURE` (Display settings). (`fwb` + `Settings`)
- **Hide developer status** — hides ADB/dev-options state from apps. (`fwb` + `Settings`)
- **Advanced reboot** entries hidden while the keyguard is showing.
- **Hotspot from the QS internet dialog** now asks for the device to be unlocked first.
- **Doze**: on devices without an AOD brightness sensor the black front scrim is
  cleared instead of staying on top of the screen after doze.
- **SystemUI `WakeLock`**: release is skipped when the lock is not held, preventing
  the "WakeLock under-locked Doze" crash.
- **Spoofing**: GMS props are also applied in the `persistent`, `pixelmigrate`
  and restore processes so Google account restore works.
- **Privacy chip** now appears for all privacy events (upstream compared the
  wrong `forceVisible` state).
- **Rounded adaptive icon mask**, rounded corners on the activity open/close
  animation, and an exit-animation boost for apps.
- **OOS-style Settings theme**: preference category headers and switch widgets
  restyled to match the redesigned About Phone page.
- **About Phone redesigned** — banner card, device-name row, storage card and a
  system-info card (color accents, night variants), replacing the stock list.
  The banner shows `ProjectAshes | <version> | <build type>` from the `ro.ashes.*`
  props; the source ROM's wordmark artwork was dropped. The system card reads the
  SoC, RAM/ZRAM, display, battery and camera info from the device.

### Fonts

- **Google Sans** is the default body + headline family.
- **JetBrains Mono** is the default monospace family (`fonts.xml`).
- Added selectable **Volte Round** and **Linotte** font packs, plus Google Sans Medium.

### Fonts — fixes

- The JetBrains Mono TTFs were referenced by `fonts.xml` but never declared as
  `prebuilt_font`, so they never reached `/system/fonts` and monospace fell back to
  the default family. They are now built into the image.
- The `google-sans*` families asked the variable Google Sans for `wght=500/700`
  inside single-font families, which this platform ignores — medium and bold text
  rendered regular. Static 400/500/700 instances are now generated from the Pixel
  variable font and shipped in `/product/fonts`.

### Torch brightness

- **Torch strength control** — long-press the flashlight QS tile while the torch is on
  to get a brightness slider. Implemented as a `libcameraservice` extension
  (`CameraProviderExtension`, adapted from LMODroid) that drives the alioth
  `pm8150l` LED nodes, plus `CameraProviderManager` hooks, ueventd ownership and a
  `sysfs_torch` SELinux type. Falls back to the plain on/off toggle when the device
  reports no strength levels.

### Play Integrity

- Certified build properties now use the Lunaris `FIELD:value` list
  (Pixel 9 Pro `caiman_beta`, Android 16, SPL 2025-10) instead of the old
  Nexus 5X / Android 8.0 tuple.
- `PropImitationHooks` no longer aborts key attestation for Play Integrity, so the
  keybox-spoofed chain is actually used.
- A PIF JSON picked in Settings now takes precedence over the built-in list.

### Game Space

- Ported the GameSpace app (built in-tree), SystemUI `GameSpaceManager` with
  fullscreen-intent suppression, Settings entry, and the `GameManagerService`
  `GAME_OVERLAY` → `DeviceConfig` bridge.
- `GameSpaceManager` needs the App Lock API upstream; replaced with a
  notification-visibility check so it builds on stock AOSPA.

### Spoofing / Play Integrity

- **Keybox attestation spoofing** (TrickyStore-style, in-ROM, no root):
  `KeyboxImitationHooks`, `KeyProviderManager`, `KeyboxUtils`, `KeyboxChainGenerator`,
  hooked into `KeyStore2.getKeyEntry`, `KeyStoreSecurityLevel.generateKey` and key deletion.
- **Keybox XML picker** in Settings → System → Spoofing; the file is stored verbatim in
  `Settings.Secure.KEYBOX_DATA`.
- **PIF / GMS spoofing** via `PropsHooksUtils`, plus **Google Photos** spoof
  (Pixel XL, unlimited storage) and **per-app** spoofing from a JSON map.
- Repackaged **bcpkix** in `external/bouncycastle` (needed to build spoofed chains) and
  enabled the EC/ECDSA provider.
- Registered `KEYBOX_DATA`, `VBOOT_KEY`, `VBOOT_HASH` in `SecureSettingsValidators`
  and the secure backup list — without this the writes are rejected and spoofing never activates.

### Launcher

- Synced the AOSPA-alioth Launcher3 branch: **themed icon support** (system + all-apps
  toggle), clear-all button in recents, Pixel Launcher dimensions, search icon removal,
  usage-stats/surface-flinger permissions, several recents/NPE fixes.

### Platform / performance

Taken from AOSPA-alioth `frameworks_base`:

- Immersive navigation, AOD refresh cap, advanced reboot, PowerOffAlarm notification.
- `ViewRootImpl` max fling ticks 24, `Trace` debug tracing off on production builds,
  `-O3` for `core/jni`, ThinLTO for `libandroid_runtime` and `libandroid_defaults`.
- APK signature scheme v1 for API 30+, default aspect-ratio limit removed for old apps,
  `MEDIA_MOUNTED` broadcast blocked for restricted apps.
- Strict standby policy, binder proxy tracking eng-only, location/mic icons exposed to Tuner.

From RvOS-CLO:

- CLO security baseline bumped to `LA.QSSI.13.0.r1-17000-qssi.0` in
  `frameworks/av`, `frameworks/native`, `packages/modules/Wifi`,
  `packages/services/Telephony`, `packages/providers/MediaProvider`.
- `Connectivity`: allow tethering to use a VPN upstream.
- `bionic`: switch to the jemalloc allocator.
- `system/core`: disable scudo in `debuggerd`.
- `system/core`: redact dm-crypt keys in `libdm` table dumps, seal ashmem on memfd backends.
- `Connectivity`: permission check on `offerNetwork`, `ro.vendor.api_level` for ipsec,
  WiGig tethering revived.
- `art`: use `stp`/`ldp` for native calls on arm64.
- `build/make`: always use release-keys sysprops, no `su` in the product.
- `packages/services/Telecomm`: merged the CLO 17000 baseline (call-redirection and
  connection timeouts, cross-user icon validation).
- `packages/apps/Launcher3`: fast-forwarded to the AOSPA-alioth branch (themed icons,
  recents clear-all, Pixel dimensions, memory-info fixes).
- `frameworks/opt/net/wifi`: `WifiTrackerLib` min SDK 29.
- `packages/modules/Bluetooth`, `packages/apps/Nfc`, `hardware/interfaces` and the
  Qualcomm Bluetooth app: CLO 17000 baseline (avrc/OPP/ATT security fixes, NFC
  preinstalled-app filtering, audio effect lifetime fixes).
- `frameworks/av`: dropped a stale permission branch the CLO merge left inside
  `AudioPolicyService::startInput` (it did not compile).
- `frameworks/base`: `StatusHints.getUserIdFromAuthority`, needed by the new
  Telecom account-icon boundary check.

### AOSPA-alioth follow-up fixes

- SystemUI: clear the doze front scrim when there is no AOD brightness sensor
  (black screen after doze).
- SystemUI `WakeLock`: only release a lock that is still held ("WakeLock
  under-locked Doze" crash).
- QS internet dialog: require unlocking before turning the hotspot on.
- `PropImitationHooks`: also spoof in the `persistent`, `pixelmigrate` and
  Google-restore processes so account restore works.

### Fixes from the latest log review

- Certified PIF props: `Resources.getSystem()` can return the empty default array
  when the framework RRO is not visible, which meant **no spoofing at all**. A
  built-in Pixel 9 Pro fallback is used in that case, and the hook logs the
  spoofed fingerprint so this is verifiable from logcat.
- Torch: long press now opens the brightness slider even when the torch is off and
  logs the action; the camera path itself was already applying the level.
- Volte Round: shipped the full Light/Regular/Medium/Semibold/Bold family and mapped
  medium text to Semibold.
- Immersive navigation: the overlay applied (interaction mode 2) but left a 48dp
  navigation frame; the frame height is collapsed too.

### Xiaomi Parts

- Imported the LineageOS Xiaomi Parts app: HBM and auto HBM, DC dimming, ambient
  display (pickup/hand wave/pocket), clear speaker, thermal profiles, per-app
  refresh rate, refresh-rate QS tile and the numeric speed-dial-style seek bars.
  The shared `org.lineageos.settings.resources` strings are bundled with the app;
  touch profiles use a reflection proxy because the Xiaomi touch HAL Java library
  isn't linked here.

### Dialer

- Google Dialer replaced with the in-tree AOSP Dialer (default dialer, privapp
  allowlist), plus the upstream stale missed-call notification fix.

### launcher

- Ported `Use correct area for freeform icon view` and `Set scrollfriction to 0.006f`
  from Lunaris' Launcher3. The rest of that branch is Android 15 code and conflicts
  with this Android 13 tree.

### dexopt

- installd no longer generates 32-bit app images; dex2oat aborted in
  `ImageWriter::GetNativeRelocation()` while writing one for the Google app.

### Kernel

- **KernelSU-Next v1.1.1** imported into `drivers/kernelsu` (`CONFIG_KSU=y`,
  `CONFIG_KPROBES` disabled) with the non-GKI manual hooks for execveat,
  `vfs_read`, stat, faccessat, devpts and input. Install the KernelSU-Next manager
  app to grant root.

### Recovery

- Allow downgrade on A/B, skip signature verification, exfat sdcards, hide rescue mode
  in non-eng builds, unmount system, virtual A/B writes, proper shell environment
  (needs the `external/mksh` `mkshrc.recovery` target).
- Marks recovery as AOSPA Fastboot.

### Compatibility fixes made while porting

These were **not** in the source ROMs; they were needed to make the ports work here:

- `PowerOffAlarmService`: building the notification channel in the constructor runs
  before `NotificationManagerService` exists → `NullPointerException` and a
  `system_server` crash loop on every boot (ROM stuck on the boot logo). The channel
  and notification are now created lazily, on the first alarm change.
- `PropsHooksUtils`: called `getMaximumWindowMetrics()` in every process → NPE in
  WebView sandboxed processes, killing all in-app renderers. Only query it when needed.
- `PropsHooksUtils`: read `SECURITY_PATCH`/`RELEASE` while the PIF JSON ships
  `VERSION.SECURITY_PATCH`/`VERSION.RELEASE` → spoofed values were never applied.
- PIF "Update JSON" pointed at a deleted RisingOS wiki path (404) → use a live source.
- `MobileSignalController`: missing `TYPE_NETWORK_TRAFFIC` import and an undeclared
  `mAODMaxRefreshRate` field (both broken in the upstream commit).
- `Settings` network traffic: source used a boolean `NETWORK_TRAFFIC_AUTOHIDE`, this tree
  uses `NETWORK_TRAFFIC_AUTOHIDE_THRESHOLD` (KB/s) → adapted.
- `WITH_GMS` gating broke Pixel sepolicy in the board phase; GMS/Pixel stay
  unconditionally inherited (the flag only names the zip).
- Keybox spoofing demanded both an EC and an RSA key, so EC-only keyboxes were
  silently rejected ("Failed to load keybox from XML setting") and nothing was
  spoofed. Either algorithm now suffices.
- The keybox certificate chain was sorted alphabetically instead of keeping the
  order from the XML, producing an invalid chain. It is now read as `CERT_1..n`.

---

## 2026-11-28 — Xiaomi Parts permissions, DT2W, Volte hierarchy, Ashes on Fire

### Xiaomi Parts (HBM, thermal, DC dimming)

- Fixed the HBM crash loop: `HBMModeSwitch` read `getHBM()` → `null` when
  `/sys/class/drm/card0/card0-DSI-1/disp_param` was not writable and passed it
  straight to `FileUtils.writeLine()`, which threw an NPE and killed the
  persistent process (`org.lineageos.settings`) every time the switch was touched.
  The path is null-checked now and the failure is logged.
- Gave the app its own `devicesettings_app` SELinux domain (layout adapted from
  EmanuelCN's sm8250-common tree) with:
  - `vendor_sysfs_graphics` labels for `disp_param`, `hbm_status`, `panel_info`
    and the DC-dimming `dimlayer_exposure` node;
  - write access to `sysfs_thermal` for the thermal profiles;
  - ueventd/init ownership for `disp_param`, the panel backlight and
    `dimlayer_exposure`.
- Result: thermal profiles, DC dimming and HBM actually reach their nodes instead
  of being denied and only logged.
- **DC dimming kernel support** (authored by Devries, from the sm8250 exposure
  dim layer series): the `dimlayer_exposure` sysfs attribute only exists when
  `CONFIG_DRM_SDE_EXPO` is enabled in the kona display techpack. It was not, so
  the node was missing from the boot image and the app disabled DC dimming as
  unsupported. The techpack config now enables the exposure dim layer, the DSI
  display creates the node and the SDE CRTC applies a black dim layer while
  raising the backlight above the low-PWM region (1 = on, 0 = off).

### Double tap to wake

- Kernel: enabled `CONFIG_TOUCHSCREEN_COMMON`, so `tp_common` creates
  `/sys/touchpanel/double_tap` and the focaltech driver registers its store
  handler (verified in the built `Image`).
- Device overlay: `config_doubleTapKeyCode=143` (KEY_WAKEUP, the code the touch
  driver emits) and the default behaviour set to wake, so
  Settings → System → Gestures → Off-screen gestures → Double tap exists.
- `KeyHandler`: the double-tap wake gesture skips the proximity-sensor wait,
  which added latency and powered up the ultrasound sensor DSP on every wake.

### Fonts

- **Volte Round** now follows the requested weight hierarchy when selected:
  headings and titles use Semibold, body text stays Regular, secondary Material
  text, buttons and dialogs are Regular, and the status bar clock uses Regular.
  The default typography is untouched.
- `Typeface.updateDefaultFont()` now resolves `sans-serif-medium` from
  `config_bodyFontFamilyMedium` instead of hardcoding weight 500, so each font's
  medium family (Volte Round Semibold, Linotte SemiBold, …) is honoured.
- Added `config_statusBarClockFontFamily` (defaults to the old
  `config_headlineFontFamilyMedium`) so a font overlay can change the clock family
  without changing the default.

### Play Integrity / keybox

- Keybox attestation now uses the spoofed profile for the attestation IDs
  (brand/device/product/manufacturer/model) and for `osVersion`,
  `osPatchLevel`, `vendorPatchLevel` and `bootPatchLevel`, instead of the real
  device values. The authorization list is emitted in ascending tag order like
  KeyMint. This removes the "certified fingerprint + real-device attestation"
  mismatch that kept Play Integrity at BASIC.
- The attestation log now prints `os=` and `patch=` so this is verifiable from
  logcat.
- **Real-key leaf hack (adapted from Lunaris-AOSP 16.2 / Project-PenguinOS).**
  The old path returned a software key pair from `generateKey()` before creating
  the real TEE key, so DroidGuard could not sign with the attested key and the
  verdict stayed BASIC even with a valid keybox. Now:
  - `generateKey()` creates the real TEE key first and rewrites its chain
    afterwards; the chain is persisted with `updateSubcomponents()`.
  - `KeyboxCertificateHacker` keeps the real leaf's public key, subject, serial,
    validity and non-attestation extensions, replaces RootOfTrust
    (verified/locked), OS/vendor/boot patch levels and the attestation IDs from
    the spoofed profile, re-signs with the keybox and appends the keybox chain.
  - `getKeyEntry()` leaf-hacks chains for keys created before the keybox import;
    software cert generation remains only a TEE-failure fallback.
  - `KeyboxUtils` picks a usable signing slot, verifies the private key matches a
    certificate and orders the chain by issuer/signature.
  - `Build.VERSION.RELEASE/SECURITY_PATCH/SDK_INT` are written through Unsafe
    with read-back verification, so PIF fields can no longer fail silently.
  - Logs: `KeyProviderManager: Loaded keybox: source=… EC=… certs/key RSA=…` and
    `KeyboxImitationHooks: leaf-hacked chain for <alias> … os=… patch=…
    persisted=…`.
- This still requires a valid, non-revoked keybox and a matching PIF profile;
  after importing a keybox, force-stop GMS/Play Store (or reboot) so DroidGuard
  creates a fresh key.

### Settings fixes

- **Connected devices stripes** — the ten `GroupPreferenceCategory`
  placeholders were never hidden, so each empty category drew dividers and the
  page looked striped with Bluetooth off. The controller is now bound to
  `group_connected_device_list` instead of `group_one`, the container and groups
  start hidden, and `GroupUtils` reveals the "remaining" group when it receives
  its first device.

### AOSPA-alioth fixes and improvements

Kernel (`8e989709c068`, `757c2eae4c5b`, `df1ecb6bcb4a`, `362ebfd32fd4` and the
4.19.260 range):

- Subsystem restarts default to `RESET_SUBSYS_COUPLED`; modem and adsp crashes no
  longer panic the kernel; SSR failures are always ignored.
- Linux 4.19.259 → 4.19.260 (56 stable commits, one conflict in the `hub.c`
  comment fixed by hand).

Framework / Settings / vendor:

- `DeviceConfig`: force-enable `VOLUME_SEPARATE_NOTIFICATION`, so the separate
  ring/notification volume UI that this tree already ships actually works.
- Zygote installs its seccomp filter regardless of the SELinux mode.
- Raw audio decoder max sample rate raised to 192 kHz.
- Settings: fixed a memory leak in four fragments, stopped resetting A2DP offload
  when toggling developer options, and added long-press-to-copy on the Wi-Fi QR
  password.
- `vendor`: `debug.sf.frame_rate_multiple_threshold=60` (fewer needless refresh
  switches on the 120 Hz panel) and `/proc/net/unix` restricted to the owner
  after boot.

### Ashes on Fire

- New top-level Settings section ("Ashes on Fire"), modelled on VoltageOS
  Powerhub, for device tweaks adapted from other ROMs. First batch, with working
  backends:
  - **Volume keys wake device** (`PhoneWindowManager`)
  - **Volume panel on left** (`VolumeDialogImpl`)
  - **Double tap to sleep** on the shade and lock screen
    (`NotificationPanelViewController`)
  - **Alert only when screen is off** — mutes notification sound and vibration
    while the screen is on (`NotificationManagerService`)
  - **Kill button in notification options** — force stop from the notification
    guts, with a system-package guard (`NotificationInfo` /
    `NotificationConversationInfo`)
  - **Game spoofing** (`persist.sys.pixelprops.games`, already honoured by
    `PropsHooksUtils`)
- Sources credited in the commits: VoltageOS Powerhub (13) for the
  shade/notification toggles, AOSPA-alioth for the platform fixes, EmanuelCN for
  the Xiaomi Parts sepolicy layout.
- **Fixed the empty screen.** This Settings fork's custom screens have to inflate
  their XML from `onCreate` with `addPreferencesFromResource()`; relying on
  `getPreferenceScreenResId()`/`onCreatePreferences` launched the fragment but
  left it blank. The screen now uses the working pattern and flat preference
  categories, and logs its creation and any missing keys.
- **Haptics category** — optional vibration for the notification shade pull-down,
  volume-level changes and brightness-slider changes. All off by default, with
  per-feature `Settings.System` switches in Ashes on Fire; the hooks use
  SystemUI's `VibratorHelper` with `EFFECT_TICK`/`USAGE_TOUCH` and throttle
  brightness to 5 % buckets.
- **Icons** — every Ashes row now has a Phosphor (regular, MIT) vector icon that
  follows the accent tint instead of plain text.

### Launcher3

- Ported the first batch of customizations adapted from VoltageOS Launcher3 (13),
  one commit per source change with the original authors preserved and sign-off
  added (the history was rewritten to fix a squashed commit):
  - **Wallpaper scrolling** on/off, **wallpaper zooming**, **short parallax** and
    **single-page centering** (`WallpaperOffsetInterpolator`,
    `BaseDepthController`).
  - **Max lines for app labels** (`BubbleTextView`, `FolderIcon`).
  - **App drawer search bar** toggle.
  - **Dark status bar** and **hide status bar** on the home screen.
  - **Background blur depth** for recents and the drawer.
  - **Manual restart** preference.
  - **Recents and app drawer background opacity**.
- The settings entries are wired into this tree's existing
  `launcher_preferences.xml` instead of Voltage's separate fragments.
- Still pending from the Launcher3 list: hotseat background/opacity, recents
  memory info, task locking, QSB corner radius, phone taskbar, extra grids,
  resize-any-widget, and QuickSpace.

### DisplayFeature color modes

- Ported the MIUI display-feature colour stack from the working sm8250-common
  tree (Adithya R / Tkiliay, original commits preserved):
  - **ColorService** — maps the MIUI colour modes to the
    `vendor.xiaomi.hardware.displayfeature` HAL, restores the mode after AOD,
    and injects the 3D LUT for the advanced modes.
  - **HAL** — imported the alioth displayfeature service, implementation,
    client libraries, `libtinyxml`, and the MIUI `miLut_*` tables; the VPP
    engine is enabled for the DPPS path.
  - **Framework/Settings overlays** — Vivid, Saturated, Original, Advanced
    Saturated/Original/P3/sRGB replace the AOSP Natural/Boosted/Automatic
    entries.
  - **Sepolicy** — displayfeature domains, hwservice/vndservice labels,
    property contexts, and `devicesettings_app` client access.
- `hardware/xiaomi` now exposes the full HIDL interface, including
  `sendMessage`/`registerCallback` and the `Status` returns, so the Java
  client matches the vendor service.

### Back gesture, keybox and DC dimming fixes

- **Gestural navigation API** — ported AOSPA-alioth `19e1b82320d0`
  (`setBlockedGesturalNavigation`): blocks the edge-back input channel and the
  shade pull-down while gestural navigation is disabled.
- **Play Integrity `-66`** — Keymaster rejects `ATTESTATION_ID_*` with
  `CANNOT_ATTEST_IDS`; the real TEE key is now generated without the ID tags
  and the keybox leaf adds the spoofed identity back. This removes the
  cert-generation-only fallback that could not sign.
- **DC dimming** — the SDE exposure layer now sets
  `SDE_CRTC_DIRTY_DIM_LAYER_EXPO`, and the sysfs writer no longer takes
  `panel_lock` twice. The layer only visibly dims below the panel threshold
  (~440), so test at low brightness.
- **HBM tile broadcast** — declared `org.lineageos.settings.hbm.UPDATE_TILE`
  as a protected broadcast; the tile updates were being dropped by AMS.
- **SystemUI** — separate lock-screen double-tap-to-sleep toggle (with the
  AOD/pulsing half), runtime volume-panel side changes, volume haptic gating
  for hardware keys, and a hardened notification kill button.
- **Launcher3** — second batch: app-drawer/recents opacity defaults, tablet
  drawer transparency, restart toast, music-search accessibility label,
  square drawer cells, row-height clipping fix, blur-radius gating, and
  hotseat QSB width.

### Latest fixes

- **Immersive navigation no longer breaks the back gesture.** AOSPA's old
  "hide gestural navigation hint bar" feature toggled the very overlay the
  Immersive Navigation switch enables, so enabling immersive quietly dropped
  the nav bar back to three-button mode. Reverted upstream-style; the
  "Gesture bar" switch is gone with it.
- **Torch strength slider works.** The flashlight tile forced
  `handlesLongClick = false`, making the seekbar dialog unreachable. Long
  press opens the slider again when the HAL reports more than one level.
- **"Alert only when screen is off" is no longer inverted.** The backing key
  means "alert while the screen is on", so the switch was showing the
  opposite of what it did.
- **Abstruct removed** (11.4 MB; adapted from RvOS `de9d952`).

### Verified

- The pa-sanji AW8697 vibrator HAL (`hardware/xiaomi` AIDL V2,
  `aw8697_haptic_new` kernel driver, firmware, VINTF and sepolicy) was already
  complete in this tree and builds; no changes were needed.

---

## 2026-11-29 — integrity, colour modes, upstream ports and new features

### Play Integrity

- Replaced the certificate-only fallback with Lunaris's generate-and-import
  design (Pranav Vashi, ported): a real software key is created, its
  attestation chain signed with the keybox, and the private key imported via
  `IKeystoreSecurityLevel.importKey()`. The TEE is never asked to attest the
  spoofed IDs, so `-66 CANNOT_ATTEST_IDS` can no longer degrade the chain to
  one that cannot sign.

### Display feature / colour modes

- The MIUI displayfeature HAL was failing to load because
  `libstagefright_foundation-v33.so` was missing; it is now shipped under the
  versioned name the prebuilt blob links.
- Torch strength dialog moved to the UI thread; it was crashing with
  `CalledFromWrongThreadException` when posted from the background looper.

### Upstream ports (AOSPA-alioth)

- media: C2D conversion fixes (decode crash mid-playback).
- kernel: asoc supported formats (call recording), `kmap_atomic` preemption,
  AAC 384k cap, alioth Unicode/SDCARD_FS config.
- frameworks/base and Settings: battery-stats reset, Smart 5G, multi-SIM
  ringtone, clipboard-overlay toggle, QS/font/clock/media flags, screen
  recorder preferences, charging-animation accent, plus assorted polish.
- build/make: 0-compression target files, lock-contention logging only on eng.
- recovery: quieter encryption mount checks.
- vendor/aospa: `MainSwitchPreference` helpers, Albanian APNs.

### New features

- **Hide screen-capture status** toggle (screen-record icon and the recording
  notification's status-bar icon).
- **Split notification shade** for large screens.
- **Launcher3 4×6 grid**, with the smartspace clipping fix: the pinned
  smartspace is measured at one row while its content is fixed at 104dp, so
  on grids taller than five rows it clipped to nothing; it now spans two rows.
- **OmniJaw weather** provider and widget, feeding At a Glance and the lock
  screen.
- Removed the **volume panel on left** and **notification kill button**
  features.

### Tester-reported fixes

- **Hide screen capture** now does what it says. Two builds were spent hiding the
  visible indicator, which is not the feature: apps detect a capture through the
  framework, not the UI. On Android 13 a media projection creates a private
  virtual display, and `DisplayManager` delivered its add/remove events to every
  registered listener regardless of access, so any app with no permissions got a
  free recording indicator. Those events are now withheld from apps that cannot
  access the display, including the stop event, whose access list had to be
  snapshotted before the display is torn down. The recorder itself is untouched,
  and the notification icon and stop-dot hiding from the earlier attempt are
  kept. App-facing vectors left: none known.

- **Colour modes** stopped changing after the first switch. The displayfeature
  HAL returned `status:1` on every apply after the teardown and expert-mode
  pre-transition calls, so the panel only changed colour once per boot. The
  requested mode is now applied directly, once.

- **Colour modes** also needed the CIT sensor HAL: the displayfeature HAL links
  `libclient2slpi.notifier.so`, which needs
  `vendor.xiaomi.hardware.citsensorservice@1.1.so`. The interface libs,
  implementation, service binary and init rc are shipped.

- **GameBar** could not be opened: its settings screen relaunched the usage
  access screen on every resume, so leaving that screen jumped straight back
  into it. It now asks once per entry.

- **Locking recents tasks** only hid the task in the launcher while the system
  still removed it, so Clear All always killed it. The launcher now stores the
  lock list in the settings key the system reads, and
  `RecentTasks.removeAllVisibleTasks` honours it.

- **OmniJaws** weather in At a Glance had no condition icon. The text size was
  already the same as the reference ROM; the card's title is dropped because the
  date layout has no title view, so only the icon was missing. The condition
  drawable is now resolved from the OmniJaws package, falling back across its
  icon sets.

- **Split notification shade** is now landscape-only; the "Ashes on Fire" switch
  was forcing it in portrait as well.

- **Dialer** replaced with the VoltageOS 13 dialer: call recording (manual and
  auto, selectable source/format), call statistics, reverse-lookup providers,
  Material You and OOS-style in-call UI, SmartMute, proximity-sensor option.
  Imported as a merge so upstream authorship is preserved; our stale
  missed-call notification fix is re-applied and its Lineage-only permission
  dependency dropped.

- **GameBar 2.0**: in-game overlay with FPS, CPU, GPU and memory readouts,
  foreground-app detection, quick-settings tile and settings screen, wired to
  the alioth sysfs nodes.

- Battery-stats reset now requires `RESET_BATTERY_STATS`; it was reachable
  without any permission check.

- The bootloop from the previous build was a missing privapp permission:
  GameBar declares `PACKAGE_USAGE_STATS`, which is `signature|privileged`, so
  `system_server` aborted in `PermissionManagerServiceImpl.onSystemReady`.
  `XiaomiParts` now ships a privapp allowlist. The file has to end in `.xml` —
  `SystemConfig` skips anything else, so the module installs it under its real
  name now.

### Launcher

- Recents quick-action toggles: screenshot, clear all, and Lens visibility.
- Memory info in recents (off by default). Reads happen on a background thread
  at most once a second and only while the overview is visible, so nothing runs
  on the main thread or while recents is closed.
- Locked recents tasks, with lock/unlock toasts.
- Custom themed icon packs: the picker lives in ThemePicker and the launcher
  resolves the selected pack's icon map, caching it per pack and falling back to
  the built-in map when the pack is missing or has no map.
- Bug fixes: clearing an empty recents list, tablet taskbar crash with the
  search bar disabled, left/right cutout in the tablet app drawer, RTL margin in
  the all-apps education view, disabled seekbar icons invisible in dark theme,
  and rounded recents corners on devices without a round screen.

### Removed

- Audio HAL source fixes were not kept: the device ships Xiaomi's prebuilt
  `audio.primary.kona.so`, which overrides the in-tree HAL, so those commits
  would have shipped nothing.

## 2026-11-30 — split shade on phones, compact heads-up, launcher polish

### Split notification shade

- The shade was laid out with the phone's full-width landscape values even
  though each half only gets half the screen. In split on a phone it now uses
  2 Quick Settings columns instead of 4, 3 tile rows instead of 2, and the
  "skinny notification" side padding is not applied to the already-halved
  column. Panel and scrim margins are 16 dp instead of 0, and the tiles page
  margin is half the horizontal margin so the page snaps in after a swipe.
- The notification side padding hardcoded a divisor of 4 instead of using the
  real Quick Settings column count; fixed.
- Nothing changes with the switch off, in portrait, or on tablets.
- Known limitation: the split transition distances (400 dp / 600 dp) are taller
  than a phone's landscape viewport (about 393 dp), so the scrim ramp can top
  out early and settle when the drag ends.

### Launcher

- The pinned At a Glance card sat about 63 dp lower on 4×6 than on 5×5. It was
  given two grid rows whenever the grid had more than five rows, and the card is
  centred inside that row, so the extra row pushed it down. The span now depends
  on whether one row is tall enough for the card's fixed height; grids whose rows
  are shorter still span two rows to avoid clipping.

### Notifications

- **Compact heads-up** switch: heads-up notifications use a single-line compact
  card instead of the two-line layout. Off by default. Notifications with a
  full-screen intent keep the normal layout, and the messaging inline-reply
  variant is not included.

### Settings

- **Ashes on Fire** regrouped: the Status bar section held two sleep gestures,
  the shade layout and a privacy switch, while Buttons held a single row. Now
  Buttons and gestures / Display / Notifications / Haptics / Gaming / Weather.
- The screen-capture summary described the old indicator-only behaviour; it now
  says apps cannot detect the recording.
- Removed four category summaries that were never displayed and described
  features that do not exist. Added search keywords so rows are found by the
  words people actually search for.

### Play Integrity

- Logs now report the loaded keybox's signing-certificate serial and expiry, and
  warn when a certificate has expired. A real Google-rooted keybox loads and the
  generate-and-import chain is persisted, so the remaining DEVICE verdict is
  decided by Google against that keybox and the spoofed fingerprint — it is not
  fixable from the ROM alone. A valid, non-revoked keybox is required.

## Not included

- **Dolby** — skipped. `pa-sanji/android_hardware_dolby` has a working alioth Stage 1 port.
- **Lunaris Dialer** — not ported. The tree ships the VoltageOS 13 dialer instead;
  the Lunaris/Penguin dialer exists only on an unmerged branch and no Google
  Dialer prebuilt is installed.
