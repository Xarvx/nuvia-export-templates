# Nuvia export templates

Prebuilt runtimes ("export templates") for [Nuvia Engine](https://github.com/Xarvx/nuvia-engine), published as release assets, one release per engine version (`v0.1.0`, ...):

| Asset | Contents |
|---|---|
| `windows_x86_64.tar.gz` | `nuvia.exe` + `SDL2.dll` |
| `linux_x86_64.tar.gz` | `nuvia` + bundled `libSDL2-2.0.so.0` |
| `macos_arm64.tar.gz` | `nuvia` (Apple Silicon, ad-hoc signed) + `libSDL2-2.0.0.dylib` |
| `android_arm64.tar.gz` | `libmain.so`, `libSDL2.so`, `classes.dex`, manifest template, launcher icon |

You normally never touch these by hand: the engine downloads them.

```powershell
nuvia templates install all          # or: windows | linux | macos | android
nuvia export android MyGame --install
```

Set `NUVIA_TEMPLATES_URL` to use a mirror or a local folder served over HTTP.

## How they are built
- **Windows / Linux / macOS**: GitHub Actions ([workflow](.github/workflows/build-templates.yml)) checks out the engine, installs Odin, builds the runtime on a native runner of each OS, bundles SDL2, runs a smoke test and attaches the archives to the release. Run it from the *Actions* tab ("Run workflow").
- **Android**: built on a developer machine with the Android SDK + NDK using `tools/android/build_template.ps1` from the engine repository, then uploaded to the same release. Pack it without the local user name: `tar --owner=0 --group=0 --numeric-owner -czf android_arm64.tar.gz -C build/templates/android_arm64 .`

Status of each template (what has actually been run on real hardware) is tracked in the engine's [docs/EXPORT.md](https://github.com/Xarvx/nuvia-engine/blob/main/docs/EXPORT.md).

Third-party code redistributed inside the templates: SDL2 (zlib license), stb libraries (public domain / MIT).

License: zlib (see `LICENSE`).
