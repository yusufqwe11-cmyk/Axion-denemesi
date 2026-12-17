name: Build APK

on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Depoyu al
        uses: actions/checkout@v4

      - name: Zip dosyasını aç
        run: |
          if [ ! -f AXION-project.zip ]; then
            echo "HATA: AXION-project.zip depo kökünde bulunamadı."
            exit 1
          fi
          unzip -q AXION-project.zip -d /tmp/axion
          if [ -d /tmp/axion/AXION ]; then
            cp -r /tmp/axion/AXION/. .
          else
            cp -r /tmp/axion/. .
          fi

      - name: Temel dosyaları kontrol et
        run: |
          for f in settings.gradle.kts build.gradle.kts gradle.properties app/build.gradle.kts app/src/main/AndroidManifest.xml; do
            if [ ! -f "$f" ]; then
              echo "EKSİK DOSYA: $f"
              exit 1
            fi
          done
          echo "Temel dosyalar tamam."
          find . -path ./.git -prune -o -type f -print | head -n 80

      - name: Java 17 kur
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Android SDK kur
        uses: android-actions/setup-android@v3

      - name: Gradle 8.9 kur
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: APK derle
        run: gradle :app:assembleDebug --no-daemon --stacktrace

      - name: APK'yı yükle
        uses: actions/upload-artifact@v4
        with:
          name: AXION-debug-apk
          path: app/build/outputs/apk/debug/*.apk
