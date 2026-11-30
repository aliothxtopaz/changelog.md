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

## 0.1 — 2026-11-30 (fixes from tester reports)

Every report below was traced to a specific commit or a missing companion commit, not to
guesswork. Every fix names the cause.

### Play Integrity

- **GMS always received the fabricated attestation chain.** The KeyPairGeneratorSpi
  called the generate+import path *before* the real TEE key generation, so the
  real-TEE leaf hack never ran for GMS targets. That path builds its `RootOfTrust`
  from `getBootKey()`/`getBootHash()`, which have no vbmeta digest to read on this
  device and are therefore invented. Removed the pre-emption so the real key is
  generated and leaf-hacked first, with the import path kept as the fallback when
  generation throws.

- **A spoofed fingerprint could contradict itself.** A profile supplies
  `BRAND`/`PRODUCT`/`DEVICE` and a `FINGERPRINT`, and the fingerprint's first field
  has to match them. The string was applied verbatim, so a profile pasted from a
  different device shipped a mismatch (for example a `cheetah` product with a
  `bluejay` device) and the build was rejected while BASIC — which only needs a
  well-formed product — still passed. The fingerprint's brand/product/device field
  is now rebuilt from the profile's own props, and `RELEASE`/`ID`/`TYPE`/`TAGS` are
  derived from the fingerprint instead of being copied separately.

### Display

- **Colour modes would not change.** The overlay replaced the AOSP modes
  (`0`/`1`/`3`) with vendor RenderIntent ids (`256`–`269`). Those ids are only
  honoured when the display HAL advertises the matching RenderIntents, and this
  HAL advertises none of them — so SurfaceFlinger logged `map unknown … Unknown
  RenderIntent` and fell back to native, while the framework kept requesting mode
  `0`, which the overlay had removed. Restored `{0, 1, 3}` and taught `ColorService`
  to drive the same panel tuning from them, keeping the old ids as aliases so a
  persisted vendor value still applies until the next pick.

### Launcher

- **At a Glance vanished on the 4x6 grid.** The pinned smartspace claimed two grid
  rows whenever the grid had more than five rows, so on 4x6 its content was pushed
  into row 1 — where migrated icons and folders live. Reverted the row-span rule to
  the previous behaviour.

### SystemUI

- **Hide capture status did nothing while recording.** The notification posted by
  `startForeground()` for the whole recording still used the red capture icon; only
  the error and processing notifications had been changed. It now uses the
  transparent icon and drops the chronometer and red tint while the setting is on.
  Android 13 cannot remove a foreground-service row at all, so while the setting is
  on the recording now uses a LOW-importance channel that keeps it silent.

- **Double-tap-to-wake woke the device and then put it straight back to sleep.**
  The gesture is detected twice: `KeyHandler` wakes the device, then SystemUI's
  pulsing gesture listener sees the same `ACTION_UP`. Because the wake had already
  cleared `isDozing`, that listener fell through to its double-tap-to-*sleep* branch
  and called `goToSleep()` a few hundred milliseconds later. Measured on device:
  5 of 6 double-tap wakes re-slept within 1.3 s, and 0 of 3 power-button wakes did.
  The gesture's dozing state is now latched on `ACTION_DOWN` and the whole gesture
  is treated as a wake, plus taps in the shade are ignored for 1.5 s after dozing
  ends because the waking input is delivered late.

### Settings

- **Settings → Notifications crashed.** The heads-up switch inflates
  `co.aospa.framework.preference.GlobalSettingSwitchPreference`, but the commit that
  adds that class was never merged into this branch, so the preference manager threw
  `ClassNotFoundException` and killed the screen. Ported the missing class and its
  `GlobalSettingsStore`.

- **Split notification shade removed.** It never worked reliably on a phone; the
  toggle and its strings are gone.

---

## Not included

- **Dolby** — skipped. `pa-sanji/android_hardware_dolby` has a working alioth Stage 1 port.
- **Lunaris Dialer** — not ported; the ROM ships the Google Dialer prebuilt.
