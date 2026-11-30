# PicPins

Expo SDK 55 / React Native photo-annotation app.
iOS bundle ID `com.mitchellsparkes.picpins`, Expo project `@mitchellsparkes/picpins`.

## Releasing

### Decide first: new build or OTA update?

**OTA update is fine** only when all of these are true:
- Only JS/TS code or files under `assets/` changed.
- `package.json` dependencies and `app.json` are unchanged. This includes `version`: `runtimeVersion` uses the `appVersion` policy, so an update only reaches installs with the same version it was published from.
- The installed build has a channel. Production builds made before `"channel": "production"` was added to `eas.json` have none, so they can't receive OTA updates.

**A new build is required** for anything else: adding, removing or upgrading native packages; changing `app.json` plugins, permissions (`infoPlist`), icons or splash; upgrading the SDK; or changing the app's App Store download size.

### New App Store build (iOS)

Pushing to the `release` branch runs `.eas/workflows/release-ios.yml` on Expo's servers. It does a production build, then uploads to TestFlight. Build numbers auto-increment (`autoIncrement` with `appVersionSource: remote`).

1. If the version in `app.json` is already live on the App Store, bump `expo.version` (e.g. 1.0.8 → 1.0.9). App Store Connect rejects uploads for a version that's already been released.
2. Merge the work into `main`.
3. `git push origin main:release`
4. Watch progress at expo.dev > PicPins > Workflows. When TestFlight processing finishes, submit for review in App Store Connect.

Each run uses one iOS build from the EAS plan, so don't push work-in-progress to `release`.

Manual alternative: GitHub Actions > "EAS Build" (`.github/workflows/eas-build-tpi.yml`), which needs the `EXPO_TOKEN` repo secret.

### OTA update

```sh
eas update --channel production --message "<short summary>"
```

## Environment

On the local dev network, prefix EAS CLI commands with `NODE_TLS_REJECT_UNAUTHORIZED=0` (SSL quirk). This isn't needed in cloud sessions or in EAS Workflows.
