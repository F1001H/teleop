# Custom Quest 3 controller-reader APK (patched fork)

> **Note for users of this repository:** this document was written inside the original lab setup. It mentions
> `quest_teleop_driver.py` and `launch_teleop.sh`, which are robot-specific scripts that are **not** part of this
> repository. The *Deploying* and *Python-side fix* steps below are already taken care of when you install from
> this repository with `pip install .` (see [README.md](README.md)); they only matter if you rebuild the app or
> install `oculus_reader` from another source.

This directory is a source snapshot of a patched fork of
[`jborbik/oculus_reader`](https://github.com/jborbik/oculus_reader) (the original author's actively-maintained
Quest 3 / modern OpenXR fork of `rail-berkeley/oculus_reader`), used to build the on-headset app that
`quest_teleop_driver.py` reads controller pose/buttons from over adb/logcat.

Build artifacts (`app/build/`, `app/.cxx/`) and the fork's own `.git` history were intentionally excluded when
this snapshot was taken - only the source needed to rebuild is kept here.

## Why a custom build was needed

The stock `rail-berkeley/oculus_reader` app reports each controller's pose as
`inverse(headPose) @ handPose` - i.e. relative to the headset's own drifting SLAM head-pose estimate. Every
sample is corrupted by head-tracking drift, which jumps whenever a controller leaves and re-enters camera view
even with the headset stationary. This made per-session tap-based calibration the only workaround, and even that
degraded over a session. Patching the on-headset app to report a stable, non-head-relative pose eliminated the
problem at the source and removed the need for calibration entirely.

## The three patches applied

Relative to the unmodified `jborbik/oculus_reader` fork, `app/src/main.cpp` and `app/src/Remotes.h` were changed:

1. **Removed head-relative wrapping** - report the controller pose directly in the app's session/reference
   space instead of `headPoseMatrix.Inverted() @ handPose`.
2. **Switched grip pose -> aim pose** (`in.LeftRemotePointPose` / `in.RightRemotePointPose`, already computed by
   the framework - no framework patch needed). Grip pose's axis convention is hand-posture-relative and mirrors
   +X between left/right hands (verified against the OpenXR 1.0 spec, `semantic_paths.adoc`). Aim pose for
   handheld motion controllers is a fixed, non-mirrored, spec-documented convention (`+Y up, +X right,
   -Z forward`) that doesn't depend on how the controller is held - this is what lets the axis mapping in
   `quest_teleop_driver.py` (`T_AXIS_ALIGN`) be one hardcoded matrix instead of a per-session calibration.
3. **Fixed swapped tracked-guard conditions** in `Remotes.h`'s transform-string builder - the `"l:"` block
   (containing `LeftRemoteTransform`) was gated on `frame_.RightRemoteTracked` and vice versa. Harmless when
   both controllers are tracked together, but breaks single-controller tracking.

See the comment blocks in `app/src/main.cpp` and `app/src/Remotes.h` themselves for the exact diffs, and the
comment above `T_AXIS_ALIGN` in `quest_teleop_driver.py` for the derivation of the axis-mapping matrix from the
verified OpenXR spec text.

## Rebuilding

Toolchain (all installed outside the repo, no root/Android Studio GUI needed):

- Android SDK at some `$ANDROID_SDK_ROOT`, with components `platforms;android-32`, `build-tools;34.0.0`,
  `ndk;27.0.12077973`, `cmake;3.22.1` (installed via `sdkmanager`)
- A JDK 17 (needed for modern `sdkmanager`/AGP; portable Eclipse Temurin build works, no root required)
- `app/local.properties` (not checked in - machine-specific) containing:
  ```
  sdk.dir=<path to Android SDK>
  ndk.dir=<path to Android SDK>/ndk/27.0.12077973
  ```

Build from `app/`:
```bash
JAVA_HOME=<jdk17 path> ANDROID_SDK_ROOT=<sdk path> ANDROID_HOME=<sdk path> ./gradlew assembleDebug --no-daemon
```
Output: `app/build/outputs/apk/debug/OculusTeleop-debug.apk`. The CMake build auto-fetches the public
`meta-quest/Meta-OpenXR-SDK` GitHub repo via `FetchContent` and links the public Khronos OpenXR loader (Maven
Central) - no Meta developer-portal login or gated Mobile SDK access needed.

## Deploying

Copy the built APK to wherever the installed `oculus_reader` Python package looks for it (checked via
`python3 -c "import oculus_reader, os; print(os.path.dirname(oculus_reader.__file__))"`), replacing
`APK/teleop-debug.apk`. `OculusReader()` (used by `quest_teleop_driver.py`) auto-installs this APK to the
headset on first connect if it isn't already installed.

**Don't reinstall the original `rail-berkeley/oculus_reader` APK** (e.g. via a fresh
`pip install git+https://github.com/rail-berkeley/oculus_reader.git` without checking the APK first) - that
would silently reintroduce the head-relative drift bug this custom build fixes.

## Python-side fix: `oculus_reader/reader.py`

`oculus_reader/reader.py` (the Python glue that reads logcat over adb, from the *original*
`rail-berkeley/oculus_reader` package that `pip install git+https://github.com/rail-berkeley/oculus_reader.git`
installs) has its own bug, independent of the Android app patches above:
`read_logcat_by_line`'s background thread only catches `UnicodeDecodeError` around each line's processing. A
single malformed line (e.g. split across two logcat reads, more likely right at a tracking-state transition)
makes `process_data()` raise a `ValueError` while parsing a truncated float, or return `(None, None)`. Either
way, unpatched, this either kills the background thread silently (freezing `last_transforms`/`last_buttons` at
their last value **forever**, for *both* controllers, since they're a single shared pair of dicts - not just the
controller that lost tracking) or overwrites `last_transforms`/`last_buttons` with `None` (which then throws in
`quest_teleop_driver.py`'s `spin()`).

The copy of `reader.py` in this directory (`oculus_reader/reader.py`) has the fix already applied: skip a line
that fails to parse cleanly instead of freezing/crashing on it. **This file needs to be manually copied over
the installed package's copy after any fresh `pip install` of `oculus_reader`** (find the install location with
`python3 -c "import oculus_reader, os; print(os.path.dirname(oculus_reader.__file__))"`) - pip doesn't know
about this local patch.

## Known runtime quirk: app crash on fast relaunch

The on-headset app can crash with a native `SIGABRT` (`assertion "Resumed" failed` in Meta's
`SampleXrFramework`'s `XrApp::HandleSessionStateChanges`) if it's relaunched (`am start`) before a *previous*
instance has been fully torn down (`am force-stop`). This isn't a bug in the patches above - it's an
OpenXR-session-state race in the upstream framework. If teleop stops responding after a pipeline restart, check
`adb shell pidof com.rail.oculus.teleop` - if the app died, `adb shell am force-stop com.rail.oculus.teleop`
followed by `adb shell am start -n com.rail.oculus.teleop/.MainActivity ...` clears it. `launch_teleop.sh`
force-stops the app on its own clean shutdown (`Ctrl+C`) for this reason - killing the pipeline with `kill -9`
bypasses that cleanup and can leave a stale instance running, which is what most reliably triggers this.
