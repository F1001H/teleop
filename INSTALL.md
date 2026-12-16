# Quest teleop app: quick install

Contents
- `oculus_reader/APK/teleop-debug.apk`: the built headset app (package `com.rail.oculus.teleop`), ready to sideload.
- `oculus_reader/`: the Python reader (with the logcat parsing fix in `reader.py`).
- `app/`: source of the headset app, to rebuild if needed.
- `README_ASSEMBLY.md`: what was changed relative to the upstream app, how to rebuild, known quirks.

Requirements
- Meta Quest 3 with developer mode and USB debugging enabled; `adb devices` must list the headset.
- Python 3.8+ on the PC.

Install
1. `pip install .` from this folder (installs `oculus_reader` including the APK).
2. Either let the reader install the app on first use, or sideload it yourself:
   `adb install -r oculus_reader/APK/teleop-debug.apk`
3. Test: `python -c "from oculus_reader.reader import OculusReader; import time; r = OculusReader(); time.sleep(2); print(r.get_transformations_and_buttons())"`

Notes
- If a stock `oculus_reader` app is already on the headset, uninstall it first
  (`adb uninstall com.rail.oculus.teleop`); the two builds share a package name but not a signing key.
- Controller poses are reported as OpenXR aim poses in the app's reference space (+Y up, +X right, -Z forward),
  not relative to the head. Your own code has to map these axes to your robot frame.
- Licence: Apache 2.0 (see `LICENSE`), as upstream.
