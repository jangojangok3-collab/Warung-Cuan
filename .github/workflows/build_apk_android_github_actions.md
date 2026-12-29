name: Build APK Warung Koin

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build-android:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Setup Java JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'

      - name: Siapkan folder www & index.html
        run: |
          mkdir -p www
          if [ -f "warung-koin.html" ]; then
            cp warung-koin.html www/index.html
          elif [ -f "index.html" ]; then
            cp index.html www/index.html
          else
            echo "ERROR: File warung-koin.html atau index.html tidak ditemukan!"
            exit 1
          fi

      - name: Install Capacitor & AdMob Plugin
        run: |
          npm init -y
          npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor-community/admob
          npx cap init "Warung Koin" "com.warungkoin.app" --web-dir www
          npx cap add android
          npx cap sync android

      - name: Suntikkan AdMob App ID & Izin Internet ke AndroidManifest.xml
        run: |
          MANIFEST="android/app/src/main/AndroidManifest.xml"
          if ! grep -q "com.google.android.gms.ads.APPLICATION_ID" "$MANIFEST"; then
            sed -i 's|</application>|    <meta-data android:name="com.google.android.gms.ads.APPLICATION_ID" android:value="ca-app-pub-1111442452020223~1571289156" />\n    </application>|g' "$MANIFEST"
          fi
          if ! grep -q "android.permission.INTERNET" "$MANIFEST"; then
            sed -i 's|<manifest[^>]*>|&\n    <uses-permission android:name="android.permission.INTERNET" />|g' "$MANIFEST"
          fi

      - name: Build Debug APK dengan Gradle
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Upload APK ke Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: warung-koin-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk