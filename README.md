# Tavern & Bottle Store Pro (Android Ready)

Full-featured Tavern Bar & Bottle Store POS, Crate/Single Inventory, Supplier Purchase Orders, and End-of-Shift Cash-Up app.

## Contents
- `www/index.html` — Complete web app (POS, Tabs, Inventory, Suppliers, Cash-Up)
- `capacitor.config.json` & `package.json` — Capacitor Android configuration
- `.github/workflows/build-apk.yml` — GitHub Actions workflow to build an Android APK automatically

## Push from Termux & Auto-Build APK
```bash
unzip tavern_bottle_store_android.zip -d tavern-bottle-store-pro
cd tavern-bottle-store-pro
git init
git add .
git commit -m "Initial Tavern & Bottle Store Pro Android project"
gh repo create tavern-bottle-store-pro --public --source=. --remote=origin --push
```
Once pushed to `main`, open the **Actions** tab on GitHub to download your compiled `app-debug.apk`.
