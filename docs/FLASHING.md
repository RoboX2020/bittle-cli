# Flashing patched OpenCatEsp32 firmware

Bittle X runs Petoi's open-source **OpenCatEsp32** firmware on a BiBoard (ESP32). This repo adds behaviours as patches on top of it, so you always start from Petoi's code at a known commit.

| Patch | Adds | Status |
| --- | --- | --- |
| `firmware/balance_stand.patch` (+ `balanceStand.h`) | Closed-loop two-leg stand on serial token `y` | Applies to `84dd6ef`; compiled only on a host test build; not flashed |
| `firmware/rl_handstand.patch` (+ `rlHandstand.h`, `rlHandstandWeights.h`) | On-board RL handstand policy | Applies to `84dd6ef`; not flashed |
| `firmware/nyboard_rl_bridge.patch` | RL bridge for NyBoard (original Bittle, `OpenCat`) | Targets the OpenCat repo, not OpenCatEsp32 |

Nothing here has been flashed to a real robot yet. Treat the first flash as an experiment and have the stock firmware ready (see the end of this page).

## 1. Get OpenCatEsp32 at the pinned commit

```bash
git clone https://github.com/PetoiCamp/OpenCatEsp32.git
cd OpenCatEsp32
git checkout 84dd6eff307eb2f4af6f9cbdf72f04e7d71beecf
```

## 2. Apply a patch

```bash
patch -p1 --dry-run < /path/to/bittle-cli/firmware/balance_stand.patch   # check first
patch -p1 < /path/to/bittle-cli/firmware/balance_stand.patch
cp /path/to/bittle-cli/firmware/balanceStand.h src/
```

For the RL handstand, apply `rl_handstand.patch` and copy `rlHandstand.h` and `rlHandstandWeights.h` into `src/`. Regenerate the weights from a new policy with `firmware/export_rl_handstand_cpp.py`.

## 3. Build and upload

Install [arduino-cli](https://arduino.github.io/arduino-cli/) and the ESP32 core (`arduino-cli core install esp32:esp32`). Plug the robot into the BiBoard's **USB-C data port**, not the battery charging port, with the robot switched on.

The helper script finds the port, reads the board revision from the robot, sets the matching `#define` and builds:

```bash
OPENCAT_DIR=/path/to/OpenCatEsp32 bash /path/to/bittle-cli/firmware/flash_rl_handstand.sh            # auto-detect port and board
OPENCAT_DIR=/path/to/OpenCatEsp32 bash /path/to/bittle-cli/firmware/flash_rl_handstand.sh /dev/ttyUSB0 BiBoard_V1_0
```

It uses this board setting: `esp32:esp32:esp32:FlashFreq=80,FlashMode=qio,FlashSize=4M,PartitionScheme=huge_app,CPUFreq=240,UploadSpeed=921600`. You can also open `OpenCatEsp32.ino` in the Arduino IDE with the same settings.

## 4. Check it

```bash
bittle --serial /dev/ttyUSB0 y?
```

A patched stand build answers with lines starting `#P mode` and `#Q`.

## Going back to stock

Use Petoi's official firmware uploader in the **Petoi Desktop App** to reflash the factory firmware for your board revision, or build an unpatched `OpenCatEsp32` checkout with step 3. Re-run the joint calibration in the Petoi app afterwards if the legs look off.
