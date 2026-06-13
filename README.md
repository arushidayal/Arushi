# Watchkeeper APK

## Build via GitHub Actions (no local tools needed)

1. Create a repo on GitHub and push this folder:
   ```
   git init
   git add .
   git commit -m "initial"
   git remote add origin https://github.com/YOU/watchkeeper-apk.git
   git push -u origin main
   ```

2. Go to your repo on GitHub → **Actions** tab → workflow "Build APK" will start automatically.

3. When it finishes (~5 min), click the workflow run → **Artifacts** → download `watchkeeper-apk.zip` → extract → install `app-debug.apk` on your Android device.

## Local build (requires Node.js + Android Studio)

```
npm install
npx cap add android
npx cap sync android
npx cap open android
```

In Android Studio: **Build → Build APK(s)**.
