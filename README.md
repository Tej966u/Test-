# 3D Model Ripper Pro — Android project (preview build)

This is a native Kotlin/Android Studio port scaffold based on the supplied `3D-Model-Ripper-Pro--main.zip` project. It replaces the Windows-only PyQt5/Playwright desktop shell with an Android WebView, Android download handling, and MediaStore file saving.

## Included in this project

- Native Android app shell and mobile UI
- In-app browser for Sketchfab, Fab, and CGTrader
- Platform URL detection
- JavaScript fetch/XHR response observer for candidate `.glb`, `.gltf`, and `.bin` resources
- Saves captured network resources into `Downloads/3DModelRipperPro`
- Passes website-initiated downloads to Android Download Manager
- Basic activity log and capture status

## Important capability limits

This is an **Android project source preview**, not a verified APK and not a full parity port of the desktop downloader.

The desktop source uses PyQt5 and Playwright, which cannot be run unchanged inside a standard Android app. Android WebView also does not provide Playwright's `add_init_script` capability. The current JavaScript observer is injected after page load, so it can miss requests made during initial loading. It only catches matching fetch/XHR resources visible to the page; it does not reconstruct arbitrary WebGL buffers, preserve scene hierarchy/transforms, or guarantee a complete model export.

- **Sketchfab:** use only assets/downloads you are authorized to access. The app may save visible GLB/GLTF/BIN network resources if the page exposes them after the hook is installed. It does not bypass account, creator-download, or API permissions.
- **Fab:** the same limits apply; the site may serve assets in ways the WebView observer cannot capture.
- **CGTrader:** normal site download links are handed to Android Download Manager. Sign-in, payment, and license requirements remain enforced by the website.
- **Output format:** this preview saves captured resources as-is. The format selector is a preference indicator; automatic OBJ/FBX conversion and full GLTF package reconstruction are not implemented yet.

## Build an APK

1. Open this folder in Android Studio (current stable version).
2. Install Android SDK Platform 35 and Android Gradle Plugin support when prompted.
3. Let Gradle sync.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio will show the generated APK path, usually `app/build/outputs/apk/debug/app-debug.apk`.

Or from a machine with Android SDK and Gradle configured:

```bash
gradle assembleDebug
```

Minimum Android version: Android 8.0 (API 26). Target SDK: 35.

## Recommended next engineering steps

1. Add a WebView-compatible document-start script injection mechanism and test it against current platform pages.
2. Implement a capture queue with size limits and binary streaming (avoid base64 for large assets).
3. Reconstruct GLB/GLTF packages and external buffers/textures safely.
4. Add a GLTF parser/converter for OBJ export where material/texture mapping can be retained.
5. Test signed-in and signed-out flows on real Android devices for each platform.

## Build without owning a PC (GitHub Actions)

You can build this preview APK from an Android phone using GitHub's website:

1. Sign in at https://github.com/ and create a **public or private repository** (for example `3d-model-ripper-pro-android`).
2. On the repository page, choose **Add file → Upload files**. Extract this ZIP on your phone first, then upload the *contents* of the `3D_Model_Ripper_Pro_Android` folder, including the hidden `.github` folder. If your mobile browser hides dot-folders, use GitHub's web editor to create `.github/workflows/build-apk.yml` using the included file's contents.
3. Commit the files to the `main` branch.
4. Open the repository's **Actions** tab. Select **Build Android APK**, then tap **Run workflow** if it has not started automatically.
5. Wait for the run to finish successfully. Open the completed run, scroll to **Artifacts**, and download `3D-Model-Ripper-Pro-debug-apk`.
6. Extract the artifact ZIP on your phone and tap `app-debug.apk`. Allow your browser or file manager to install unknown apps if Android asks.

This uses GitHub-hosted build machines; it does not require Android Studio or a PC. GitHub account access and Actions availability are required. This produces a debug APK for testing, not a Play Store release. The app remains an experimental preview with the capture limitations listed above.
