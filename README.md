# Quest 3 teleop controller reader

Reads the pose and buttons of both Meta Quest 3 controllers on a PC, for robot teleoperation.
It has two parts: a small app that runs on the headset, and a Python package (`oculus_reader`) that
reads the app's output over USB via adb.

This is a patched fork of [`jborbik/oculus_reader`](https://github.com/jborbik/oculus_reader)
(itself a fork of `rail-berkeley/oculus_reader`). The main change: controller poses are reported in a
fixed reference space instead of relative to the headset, which removes the drift of the stock app and
the need for per-session calibration. Details are in [PATCHES.md](PATCHES.md).

## What is in this repository

| Path | Content |
|---|---|
| `oculus_reader/APK/teleop-debug.apk` | The built headset app (package `com.rail.oculus.teleop`), ready to install |
| `oculus_reader/` | The Python reader |
| `app/` | Source of the headset app, only needed to rebuild it |
| `PATCHES.md` | What was changed, how to rebuild the app, known quirks |
| `README_UPSTREAM.md` | The original upstream readme |

The APK is a normal file in this repository. Git LFS is not needed.

## Requirements

- Meta Quest 3
- A PC with Python 3.8 or newer and adb (`sudo apt install android-tools-adb` on Ubuntu)
- A USB cable between headset and PC

## Installation

### 1. Enable developer mode on the headset (once)

1. Register as a developer at <https://developer.oculus.com/manage/organizations/create/> with the
   account the headset is logged in to.
2. In the Meta Horizon phone app: *Menu → Devices → (your headset) → Headset settings → Developer mode*, switch it on.
3. Connect the headset by USB and put it on. Accept the *Allow USB debugging* prompt and tick
   *Always allow from this computer*.
4. Check on the PC that the headset is listed as `device` (not `unauthorized`):

   ```bash
   adb devices
   ```

### 2. Remove the stock app, if present

If another `oculus_reader` build was installed on this headset before, remove it first. It uses the
same package name but a different signing key, so installing over it fails.

```bash
adb uninstall com.rail.oculus.teleop
```

### 3. Install the Python package

```bash
git clone https://github.com/F1001H/teleop.git
cd teleop
pip install .
```

This installs `oculus_reader` together with the APK.

### 4. Install the app on the headset

Either let the reader do it (it installs the app automatically the first time `OculusReader()` is
created), or install it by hand:

```bash
adb install -r oculus_reader/APK/teleop-debug.apk
```

### 5. Test

With the headset connected and the controllers switched on:

```bash
python - <<'PY'
import time
from oculus_reader.reader import OculusReader

reader = OculusReader()
time.sleep(2)
for _ in range(10):
    transforms, buttons = reader.get_transformations_and_buttons()
    print(transforms.get("r"), buttons)
    time.sleep(0.5)
PY
```

You should see a 4x4 matrix for the right controller that changes when you move it, and the button
states. The headset has to be awake: keep it on your head, or cover the proximity sensor between the lenses.

## Using the output

`get_transformations_and_buttons()` returns

- `transforms`: a dict with keys `"l"` and `"r"`, each a 4x4 homogeneous pose of that controller;
- `buttons`: a dict with the button, trigger and joystick states.

Poses are OpenXR *aim* poses in the app's reference space: +Y up, +X right, -Z forward. They are not
relative to the headset. Mapping these axes to your robot's frame is up to your own code; a fixed
rotation matrix is enough, no per-session calibration is needed.

## Troubleshooting

- **`adb devices` shows `unauthorized`:** put the headset on and accept the USB debugging prompt.
- **No data, or data stops after a restart:** the app may have crashed on a fast relaunch. Run
  `adb shell am force-stop com.rail.oculus.teleop` and start your script again. See *Known runtime quirk* in
  [PATCHES.md](PATCHES.md).
- **Poses freeze when the headset is taken off:** the headset went to sleep. Keep the proximity sensor covered.
- **After reinstalling `oculus_reader` from another source:** you get the stock app and reader back,
  including the drift. Reinstall from this repository.

## Rebuilding the app

Only needed if you want to change the headset app. See *Rebuilding* in [PATCHES.md](PATCHES.md).

## Licence

Apache 2.0, as upstream. See [LICENSE](LICENSE).
