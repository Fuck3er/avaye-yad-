name: Build Avaye Yad APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'avaye_yad_connected_source.zip'
      - '.github/workflows/build-apk.yml'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Extract project
        run: |
          mkdir app
          unzip avaye_yad_connected_source.zip -d app

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: stable

      - name: Install dependencies
        working-directory: app
        run: flutter pub get

      - name: Build APK
        working-directory: app
        run: flutter build apk --release

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: avaye-yad-apk
          path: app/build/app/outputs/flutter-apk/app-release.apk
