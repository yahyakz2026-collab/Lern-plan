# 🩺 Lernplan PWA — GitHub Pages Setup

A fully offline-capable Progressive Web App for your weekly study plan.  
Install it on your phone like a native app — no App Store needed.

---

## 📁 Files in this folder

```
lernplan-pwa/
├── index.html       ← Main app (all HTML/CSS/JS in one file)
├── manifest.json    ← PWA metadata (name, icons, colors)
├── sw.js            ← Service worker (offline caching)
├── icons/
│   ├── icon-192.png ← App icon (Android / home screen)
│   └── icon-512.png ← App icon (splash screen)
└── README.md        ← This file
```

---

## 🚀 Deploy to GitHub Pages (step by step)

### Step 1 — Create a GitHub account
Go to [github.com](https://github.com) and sign up (free).

---

### Step 2 — Create a new repository

1. Click the **+** button (top right) → **New repository**
2. Name it: `lernplan` (or anything you like)
3. Set it to **Public** ✅ *(required for free GitHub Pages)*
4. Leave everything else as-is
5. Click **Create repository**

---

### Step 3 — Upload your files

On the empty repo page, click **"uploading an existing file"** (or drag & drop):

1. Upload all files **keeping the folder structure**:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/icon-192.png`
   - `icons/icon-512.png`

2. Scroll down, write a commit message like `Initial upload`
3. Click **Commit changes**

> **Tip:** To upload the `icons/` folder, you may need to drag the whole folder, or use GitHub Desktop (see below).

---

### Step 4 — Enable GitHub Pages

1. Go to your repo → **Settings** tab
2. Scroll down to **"Pages"** in the left sidebar
3. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**
5. Wait ~60 seconds, then your app is live at:

```
https://YOUR-USERNAME.github.io/lernplan/
```

*(GitHub will show you the exact URL in the Pages settings)*

---

### Step 5 — Install on your phone 📱

**iPhone (Safari):**
1. Open the URL in Safari
2. Tap the **Share** button (box with arrow)
3. Tap **"Add to Home Screen"**
4. Tap **Add** → done! ✅

**Android (Chrome):**
1. Open the URL in Chrome
2. Tap the **⋮ menu** (top right)
3. Tap **"Add to Home Screen"** or **"Install app"**
4. Tap **Install** → done! ✅

The app now works **fully offline** after the first load. Your progress is saved locally on your device.

---

## 🛠 Optional: Use GitHub Desktop (easier file management)

If you want to update files easily:

1. Download [GitHub Desktop](https://desktop.github.com)
2. Clone your repository
3. Edit files locally, drag new files in
4. Click **Commit** → **Push** — live in seconds

---

## 🔄 Updating the app

To update content (e.g. add topics):
1. Edit `index.html` locally
2. In `sw.js`, change `const CACHE_NAME = 'lernplan-v1'` to `'lernplan-v2'`
   *(This forces all phones to download the new version)*
3. Upload/push the changed files to GitHub

---

## ✅ PWA Features

| Feature | Status |
|---------|--------|
| Offline use | ✅ Service Worker caches everything |
| Installable | ✅ Web App Manifest |
| Home screen icon | ✅ Custom medical icon |
| Progress saved | ✅ localStorage (survives offline) |
| No app store needed | ✅ |
| Works on iOS & Android | ✅ |

---

## ❓ Troubleshooting

**"Service worker not registering"**  
→ Must be served over HTTPS. GitHub Pages uses HTTPS automatically ✅

**"App not installable"**  
→ Open in Chrome/Safari (not in-app browsers like Instagram browser)

**"Old version showing after update"**  
→ Bump the cache version in `sw.js` from `v1` to `v2`

**Progress lost after reinstall**  
→ localStorage is device-specific. Progress does not sync across devices.
