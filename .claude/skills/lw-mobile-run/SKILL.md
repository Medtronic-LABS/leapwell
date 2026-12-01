---
name: lw-mobile-run
description: Run the LeapWell Flutter app (repos/uhis_lf_mobile) with `flutter run` on an emulator or device, against a chosen env (default development) - no separate APK build and install step, incremental rebuilds, hot reload. Use lw-mobile-start for a one-off APK install.
disable-model-invocation: true
---

# Run the mobile app with flutter run

Usage: `/lw-mobile-run [env]`. `env` is the config the app talks to, default `development`. It selects `repos/uhis_lf_mobile/env.<env>.json`, the same convention as `scripts/build_apk.sh` (for example `staging`, `local`). If the user says "run" with an env name ("run on staging"), use it; otherwise use `development`. Say which env you are using.

Run every step in order from the leapwell root. Show failures verbatim; never retry silently.

1. **Clone and config.**
   - `repos/uhis_lf_mobile` must be a git clone; otherwise tell the user to run `/lw-setup --only mobile`.
   - `repos/uhis_lf_mobile/env.<env>.json` must exist (gitignored; the team supplies the values). If it is missing, stop and say so, and list the `env.*.json` file names present (names only). Never print file contents or put values into commands, issues, PRs or reports.
   - If `<env>` is `production` or `training`, stop and ask for an explicit yes first: those point at live backends. Running against them is a human decision.

2. **State.** `git -C repos/uhis_lf_mobile status -sb` and `git -C repos/uhis_lf_mobile rev-parse --short HEAD`. Report the branch and SHA. Do not pull, rebase or switch branches.

3. **Dependencies.** In `repos/uhis_lf_mobile`: `flutter pub get`. If `pubspec.yaml` mentions `build_runner`: `dart run build_runner build --delete-conflicting-outputs`.

4. **Device.** `adb devices`. Use a listed emulator or phone. If none: `emulator -list-avds`, start the first AVD in the background (`nohup emulator -avd <name> -no-snapshot-load > "${TMPDIR:-/tmp}/lw-emulator.log" 2>&1 &`), then `adb wait-for-device` and poll `adb shell getprop sys.boot_completed` until it prints `1`. No AVD: create one in Android Studio (Device Manager).

5. **Run.** In `repos/uhis_lf_mobile`, with the Bash tool's `run_in_background`, so the session keeps running and you are notified when it exits:
   ```
   flutter run --flavor prod --dart-define-from-file=env.<env>.json --dart-define=APP_FLAVOR=prod -d <device-id>
   ```
   This matches what `scripts/build_apk.sh development` passes (the `prod` flavor and the `APP_FLAVOR` define), but builds incrementally and installs directly, with no APK copied or reinstalled by hand. Add `--release` or `--profile` only if the user asks.

6. **Verify.** Read the background output until it shows `Syncing files to device` / `Flutter run key commands`, or a build error (show it verbatim). Then `adb shell pidof com.medtroniclabs.uhis_next`.

7. **Report** Branch/SHA, Env, Device, Run (and the background task id), ending with `App: RUNNING` or `App: NOT-RUNNING (<reason>)`. Tell the user: hot reload and restart need the `flutter run` terminal (`r` / `R`). To get that, they run the same command themselves in `repos/uhis_lf_mobile`. To stop the background run, stop the task.
