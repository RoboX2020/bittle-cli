# Contributing

## Branches and pull requests

- Branch from `main` as `feature/<short-name>` or `fix/<short-name>`.
- One change per pull request. Say whether you tested it on a real robot, in simulation or only against the mock.

## Before you open a pull request

```bash
pip install -e .
python3 test_bittle.py      # must pass: CI runs it too
```

Firmware patch changes must still apply to OpenCatEsp32 at the pinned commit (CI checks this). If you move to a newer commit, update the commit in `docs/FLASHING.md` and the CI workflow together.

## Hardware reports

Very welcome. Include the robot (Bittle or Bittle X), board revision (the robot answers `?`), firmware version, connection type (BLE, serial, Wi-Fi) and a short clip.

## Conventions

- New combos go in `combos.json`, with a mock test in `test_bittle.py`.
- No machine-specific paths. Scripts read `ISAACLAB_DIR` and `OPENCAT_DIR` with a fallback.
- Keep checkpoints and large media out of git where you can; attach them to a Release.
