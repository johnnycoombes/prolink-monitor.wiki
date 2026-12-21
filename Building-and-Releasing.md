# Building and Releasing

## Tests (CI)

The **Tests** workflow ([`.github/workflows/ci.yml`](https://github.com/johnnycoombes/prolink-monitor/blob/main/.github/workflows/ci.yml)) runs on every pull request and every push to `main`. It runs pytest on `ubuntu-latest`, `windows-latest` and `macos-14` with Python 3.12 and 3.14, with Qt offscreen. See [Testing](Testing).

## Release builds

The **Release builds** workflow ([`.github/workflows/release.yml`](https://github.com/johnnycoombes/prolink-monitor/blob/main/.github/workflows/release.yml)) runs on pull requests, on `v*` tags, and manually.

| Job | Runner | Output |
|---|---|---|
| `build-windows` | `windows-latest`, Python 3.14 | PyInstaller folder build (not one file), zipped as `ProlinkListener-<version>-win64.zip` |
| `build-macos` | `arm64` on `macos-14`, `x86_64` on `macos-15-intel`, Python 3.14 | `.app` → dmg and zip, checked by `packaging/verify_bundle.py` |
| `publish` (tags only) | `ubuntu-latest` | Creates the GitHub Release and attaches all builds, then signs and publishes update metadata |
| `publish-existing` (manual) | `ubuntu-latest` | Re-signs an existing tag's zip. It doesn't rebuild the app. |

Both macOS architectures are built on every pull request and tag. The build dependencies are in `packaging/requirements-build.txt`: the runtime requirements, OneLibrary, `pyinstaller>=6.16`, `tufup>=0.10,<0.11` and `packaging>=24`. Qt WebEngine needs `QtWebEngineProcess.exe` beside the Qt libraries.

Pull requests also run the Windows and macOS builds and upload them as Actions artifacts. Signed update metadata covers the Windows zip only. Once signing is on, install the copy from the GitHub Release, not a pull-request artifact.

### Cut a release

1. Set `__version__` in `prolink/__init__.py` to the new number, for example `1.1.0`, and merge that to `main`.
2. Tag that commit and push the tag. The tag is the version with a leading `v`:
   ```bash
   git tag v1.1.0
   git push origin v1.1.0
   ```
3. The workflow builds the Windows zip and the macOS arm64 and x86_64 zip and dmg files, and attaches them all to the GitHub Release. The text after `v` has to match `__version__`, or the build stops.
4. If the signing secrets are set, the same workflow publishes signed update files on a release named `updates`. If they aren't set, it prints a note and still publishes the zip.

### Signing secrets

Private keys are never committed.

1. From the repository root:
   ```bash
   pip install "tufup>=0.10,<0.11"
   python scripts/tuf_init_keys.py
   ```
2. Keep the password. The script writes `packaging/tuf/keystore/` and `packaging/tuf/tuf-keys.zip` (both gitignored) and `packaging/tuf/root.json` (commit this). The Windows build copies `root.json` into the app.
3. In GitHub → **Settings → Secrets and variables → Actions**, add:
   - `TUFUP_KEYS_B64`: base64 of `packaging/tuf/tuf-keys.zip`
   - `TUFUP_KEY_PASSWORD`: the password from step 2
4. Tag a release only after `root.json` is on `main` and both secrets exist.

There are four TUF roles: `root`, `targets`, `snapshot` and `timestamp`. A signature stays valid for 90 days, and root lasts a year. Don't regenerate the keys after people are running a build that contains the old `root.json`, because those copies ignore updates signed by a different key.

The `updates` release holds `timestamp.json`, `snapshot.json`, `targets.json`, `root.json` and `prolink-listener-<version>.tar.gz`. Don't install that tar.gz by hand.

### Re-publish a zip that's already released

Use this when the versioned zip is already on GitHub and only the signed metadata is missing. Don't regenerate the keys, and don't push the tag again.

1. **Actions → Release builds → Run workflow**.
2. Branch: `main`.
3. Tag: the existing release, for example `v1.0.1`.
4. Run it. The **Sign existing release** job downloads `ProlinkListener-<version>-win64.zip` from that release and uploads the signed files to `updates`.

See [Getting Started](Getting-Started) for how the in-app update check behaves on each platform.
