# CLAUDE.md — VictorX11

Notes for AI coding agents working in this repository.

## What this repo is

VictorX11 is a fork of [termux/termux-x11](https://github.com/termux/termux-x11), the Termux X11 server
add-on. As of 2026-12-12 it carried **no Victorious-specific code** (2026-12-22: debug signing changed, see rule 3): the tree matches upstream, and the most
recent commit is an automated Gradle wrapper bump. VictorSuite's README lists it as `com.termux.x11`, a public
fork with no GitHub Release that has not been tested on a device.

- `lorie/` — the X server itself (NDK, C/C++), built from git submodules under `lorie/src/main/cpp/`.
- `lorie-app/` — the Android app (`applicationId com.termux.x11`). Two flavours: `standalone` and `sharedUid`.
- `shell-loader/` — the companion Termux package (`.deb` and `.pkg.tar.xz`) that starts the server.

The upstream README explains setup and usage. Do not rewrite it here.

## Rules

1. **Stay close to upstream.** Every change makes future syncs from termux/termux-x11 harder. Prefer syncing
   upstream over local edits, and keep Victorious-specific changes small and in their own commits.
2. **Submodules.** Clone with `--recurse-submodules`, or run `git submodule update --init --recursive`. The build
   fails without them.
3. **Signing.** The `sharedUid` APK uses `android:sharedUserId="com.termux"`, so it installs only next to a Termux
   app signed with the **same key**. In the fleet that app is VictorSuite (also `com.termux`). A sharedUid build
   signed with any other key will not install beside it.
   Since 2026-12-22 debug and CI builds sign with VictorSuite's public debug keystore
   (`lorie-app/victorsuite-debug.keystore`, the same file as VictorSuite's `app/victorsuite-debug.keystore`), the one
   Victorious-specific change here. VictorSuite will install this `sharedUid` build as its X11 companion instead of its
   old prebuilt X11 library (VictorSuite `docs/TESSERA_PLAN.md`, T2a). **Pending owner step:** release builds need
   VictorSuite's release signing key as a CI secret here; until then every build is debug-signed.
4. **No fleet integration** belongs in this repo unless the owner asks for it. VictorSuite talks to the X server
   through its own X11 channel.
5. No releases, tags or deploys without the owner's explicit say-so. Exception the owner approved on 2026-12-22: CI publishes the
   `sharedUid` APK as the `victorsuite-nightly` prerelease on every push to `master`, for VictorSuite's Companion
   Apps screen. Anything beyond that still needs the owner.

## Build

```sh
git submodule update --init --recursive
./gradlew assembleDebug        # JDK 17, Android SDK + NDK
```

APKs land in `lorie-app/build/outputs/apk/{standalone,sharedUid}/debug/`.

## CI

`.github/workflows/debug_build.yml` builds both flavours and the companion package. As of 2026-12-12 this fork
has **no Actions runs at all**, including the weekly `update-wrapper.yml`. GitHub keeps workflows switched off on
a new fork until the owner turns them on under **Settings > Actions**. Until then, a PR here gets no build check.

## Open questions for the owner

- Should VictorX11 stay a plain mirror of upstream, or get Victorious changes (branding, a fleet signing key, a
  release channel)? Nothing should change until that is decided.

---
*Victorious Framework*

## Standing documentation rule

Whenever you add a feature, add new code, or merge a PR that changes behavior in this repo, you MUST:

1. Update this repo's README to mirror the change, so a reader knows what the project does now.
2. Record the change for the Fleet Guide handbook (the offline fleet to-do manual maintained by the Fleet Guide bot), so the handbook stays current.

Shared fleet standard: [victorious-fleet CLAUDE.md](https://github.com/Victorious93/victorious-fleet/blob/main/CLAUDE.md) and [fleet-manifest ROADMAP.md](https://github.com/Victorious93/fleet-manifest/blob/main/ROADMAP.md).
