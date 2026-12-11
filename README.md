<p align="center">
  <img src="docs/banner.svg" alt="Skinbloom: watch your skin bloom" width="100%">
</p>

<p align="center">
  <b>Watch your skin bloom. Your personal skin care coach. Free, private, and it runs entirely on your phone.</b><br>
  <sub>No accounts · No servers · No paid APIs · Works offline</sub>
</p>

<p align="center">
  <a href="https://crimsondemon.github.io/skin-routine/"><img alt="Open web app" src="https://img.shields.io/badge/Web%20app-Open-e27a6a?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
  <a href="https://github.com/CrimsonDemon/skin-routine/releases/latest/download/skinbloom.apk"><img alt="Download APK" src="https://img.shields.io/badge/Android-Download%20APK-4a2a3f?style=for-the-badge&logo=android&logoColor=white"></a>
  <img alt="Cost" src="https://img.shields.io/badge/cost-%240-d9482b?style=for-the-badge">
  <img alt="Privacy" src="https://img.shields.io/badge/photos-never%20leave%20your%20device-f7ddd3?style=for-the-badge&labelColor=4a2a3f">
</p>

---

<p align="center">
  <img src="docs/screens/quiz.png" width="19%" alt="Skin quiz">
  <img src="docs/screens/scan.png" width="19%" alt="Photo check">
  <img src="docs/screens/routine.png" width="19%" alt="Routine">
  <img src="docs/screens/shop.png" width="19%" alt="Shop">
  <img src="docs/screens/progress.png" width="19%" alt="Progress">
</p>
<p align="center"><sub>Quiz → Photo check → Routine → Shop → Progress</sub></p>

## 🚀 Get Skinbloom

| | Link | Best for |
|---|---|---|
| 🌐 **Web app** | **[crimsondemon.github.io/skin-routine/](https://crimsondemon.github.io/skin-routine/)** | Any phone or computer. Open it in your browser, then *Add to Home screen* to install it. Works offline. |
| 🍎 **iPhone / iPad** | Same web app link | Open it in **Safari**, tap **Share → Add to Home Screen**. Check-in reminders appear as a banner when you open the app, because iOS doesn't allow scheduled notifications from web apps without a server. |
| 🤖 **Android APK** | **[Download skinbloom.apk](https://github.com/CrimsonDemon/skin-routine/releases/latest/download/skinbloom.apk)** | Android phones. You get notifications for check-ins. See the [install steps](#android-apk) below. |

Both are free, with no sign-up. Your data stays on your own device.

---

## 🌸 The logo

<img src="docs/logo/skinbloom-512.png" width="96" align="left" alt="Skinbloom logo">

A five-petal blossom glowing from its centre: your skin, opening up week by week. Plum, blush and coral are the app's own colours. The source files are in [`docs/logo`](docs/logo).
<br clear="left">

## ✨ What it does

| | Feature | What you get |
|---|---|---|
| 🧪 | **Skin quiz** | 8 quick questions that work out your skin type (dry, oily, combination, normal), how sensitive it is, and what you want to fix. |
| ✍️ | **Answer in your own words** | Every question takes a typed answer, plus an optional *anything else* note. The app picks up words like *greasy*, *blackheads*, *rosacea*, *tretinoin*, *pregnant* or *fragrance allergy*, adjusts the routine, and shows what it took into account. |
| 📸 | **Photo check** | Use the live in-app camera with a face oval guide, or upload a photo. A face model built into the app finds your face, ignores your eyes, brows, nostrils and lips, and maps **shine**, **redness**, **uneven tone** and **texture** on the photo. |
| 🧴 | **Your routine** | Morning and evening steps drawn as a shelf of bottles in the order you use them, with how much to use and why. |
| 📅 | **Weekly plan** | One treatment a night (retinoid, BHA, azelaic acid) with rest nights, so your skin doesn't get irritated. |
| ✅ | **Save my routine → Today** | Save your routine and the app opens to **Today**: a morning and evening checklist with tonight's treatment from your weekly plan, and the products you use. |
| 🛒 | **Shop by budget** | Pick **Budget / Mid-range / Premium** and your country's Amazon (US, India, UK, Canada, Australia). You get two well-known picks per step, each with a plain Amazon search link and no affiliate tracking. Tap *I use this* to add a product to your Today checklist. |
| 📈 | **Progress tracking** | Dated photo check-ins, side-by-side before and after, score changes, and a 4-week grid of the days you did your routine. |
| 🔔 | **Reminders** | Choose a check-in every 1, 2 or 4 weeks. The Android app sends a notification, and the website shows a banner. |
| 🛡️ | **Safety built in** | Retinoids are left out if you're pregnant, breastfeeding or under 18. Sensitive skin gets gentler picks. Every screen says plainly that this isn't medical advice. |

## 📲 Install it

### Android (APK)
1. On your phone, tap **[Download skinbloom.apk](https://github.com/CrimsonDemon/skin-routine/releases/latest/download/skinbloom.apk)** (or open the [latest release](../../releases/tag/latest)).
2. Let the download finish.
3. Open the download. If Android asks, allow installs from your browser.
4. Done. Future builds install over the old one and **keep your data**.


### Website (any phone or computer)
Open **[crimsondemon.github.io/skin-routine/](https://crimsondemon.github.io/skin-routine/)** in Chrome and tap **⋮ → Add to Home screen**. It installs like an app and works offline.

## 🧭 How to use it

1. **Take the quiz.** Answer honestly about how your skin feels a few hours after washing.
2. **Do a photo check.** For readings you can compare:
   - bare skin, about an hour after washing
   - daylight from a window in front of you, no flash and no filter
   - face straight on, filling the oval
   - same spot and time of day each time
3. **Read your routine.** Concerns tagged *from photo* came from your picture rather than your answers.
4. **Shop.** Set your budget and country, then tap *Find on Amazon*. Check the seller and price before you buy, and patch test new products.
5. **Save it.** Tap **Save my routine**. From then on, the app opens to **Today** with your checklist.
6. **Track.** Tick off each step every day. When a check-in is due, take a new photo and compare it with your first one.

> 💡 Give any routine **8–12 weeks** before judging it. Skin renews about once a month.

## 🔬 How the photo check works

```
photo ──► MediaPipe Face Landmarker (on device)
          │  find face → crop to it → mask out eyes, brows, nostrils, lips
          ▼
       skin pixels ──► Lab colour + brightness rules
                        ├─ Shine        bright, low-saturation highlights
                        ├─ Redness      patches redder than your own average
                        ├─ Uneven tone  patches darker than your own average
                        └─ Texture      fine detail (local contrast) in the skin
```

- Every score compares your skin with **your own average**, so it works across skin tones.
- If the face model can't load, the app reads an oval in the middle of the photo instead.
- **It's approximate.** Lighting can move scores by 10 or more, so trust the photos and the trend over any single number. It is **not** a medical diagnosis.

## 🔒 Privacy

Everything stays on your device. Your answers, photos and check-ins are saved in local storage, and nothing is uploaded. There are no analytics, no accounts and no API keys. If you uninstall the app or clear the browser's data, your history goes with it.

## 🛠️ Tech

| Part | Tool |
|---|---|
| App | One HTML file with plain JS and CSS (`www/index.html`) |
| Face detection | [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker), with the model bundled in `www/models` |
| Android wrapper | [Capacitor 7](https://capacitorjs.com) + Local Notifications |
| Offline website | Web app manifest + service worker (`www/sw.js`) |
| Builds | GitHub Actions: APK to the `latest` release, `www/` to GitHub Pages |

```
www/                 the app (index.html, sw.js, manifest, icons, model, vendor/)
android/             Capacitor Android project
.github/workflows/   build.yml: APK + Pages
docs/                banner and screenshots
```

## 💻 Develop

```bash
npm install
npm run serve          # http://localhost:8080
npx cap sync android   # copy www/ into the Android project
```

- Push to `main` and GitHub builds a new APK automatically.
- When you change web files, bump `VERSION` in `www/sw.js` so installed copies update.
- The APK is signed with a throwaway debug key (`android/app/skinroutine-debug.keystore`). It isn't a secret, and keeping it the same lets updates install over the old version.

## 🌐 Hosting

Free GitHub Pages hosting needs a **public** repo. To turn it on:
1. **Settings → General → Danger zone → Change visibility → Public.** Your data stays on your device either way, so this only makes the code public.
2. **Settings → Pages → Source: GitHub Actions.**
3. Push any change, or re-run the workflow. The site goes live at `https://<username>.github.io/skin-routine/`.

## ⚠️ Disclaimer

This app gives general skin care guidance and is **not medical advice**. See a dermatologist for painful or persistent acne, a changing mole, or a rash that won't settle. Product picks are well-known options chosen for their ingredients, not sponsored. Formulas, prices and availability vary by country.

<p align="center"><sub>Skinbloom · made with care, and for free 🌸</sub></p>
