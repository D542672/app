# NOVA Android WebView

A small native Android shell that opens the Pornhub website directly in an Android WebView. It does not use a catalog API, scrape metadata, download media, or replace/remove website ads. Website availability, login, playback, ads, and access restrictions remain controlled by the website.

## Build an APK with GitHub Actions
1. Create a GitHub repository.
2. Upload the **contents** of this folder to the repository root (not the ZIP file itself). Make sure `.github/workflows/build-apk.yml` is included.
3. Open the repository's **Actions** tab and select **Build NOVA Android APK**.
4. Click **Run workflow**. When it finishes, open the run and download the `NOVA-debug-apk` artifact.
5. Extract `app-debug.apk` from the downloaded artifact and install it on your Android device. Android may ask you to allow installs from that source.

## Notes
- Requires Android 6.0 (API 23) or newer.
- The age prompt is a self-attestation, not identity or age verification.
- The dark CSS is a cosmetic best-effort tint. The website can change its markup or override styles, so some pages may retain their original appearance.
- The app intentionally does not bypass geoblocking, login gates, DRM, anti-bot systems, ads, or other website controls.
- This is an independent wrapper and is not affiliated with or endorsed by the website. Check local law and distribution rules before using or publishing it.
