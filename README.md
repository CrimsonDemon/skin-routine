# Skin routine

A free skin care routine app: a short skin type quiz, an on-device photo check, a morning and evening routine with a weekly plan, budget product picks with Amazon search links, and photo progress tracking with reminders.

No accounts, servers or paid APIs. Answers and photos are stored only on the device (browser localStorage / app WebView storage).

## How the photo check works
- MediaPipe Face Landmarker (bundled in `www/vendor` and `www/models`, runs offline) finds the face, crops to it, and masks out eyes, brows, nostrils and lips.
- Simple pixel rules then score shine, redness, uneven tone and texture. It is approximate, sensitive to lighting, and not medical advice.
- If the model can't load, it falls back to reading an oval in the middle of the photo.

## Get the Android app
Every push to `main` builds an APK with GitHub Actions and attaches it to the **latest** release. On your phone, open the release, download `skin-routine.apk`, and allow installing from your browser when Android asks. New builds install over the old one and keep your data, because the app is always signed with the same key (`android/app/skinroutine-debug.keystore`, a throwaway debug key, not a secret).

## Website
The same workflow publishes `www/` to GitHub Pages when the repository is public (Settings → Pages → Source: GitHub Actions). On Android Chrome, use "Add to Home screen" / "Install app".

## Local development
```
npm install
npm run serve        # http://localhost:8080
npx cap sync android # after changing www/
```
Bump `VERSION` in `www/sw.js` when web files change so installed copies update.
