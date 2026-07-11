name: Build APK
on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Unzip project
        run: |
          if [ ! -d "JEEPracticeTimer" ]; then
            ZIP=$(find . -maxdepth 1 -name "*.zip" | head -n 1)
            [ -n "$ZIP" ] && unzip -o "$ZIP" -d .
          fi

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.2

      - name: Build debug APK
        working-directory: JEEPracticeTimer
        run: gradle assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: JEEPracticeTimer-debug-apk
          path: JEEPracticeTimer/app/build/outputs/apk/debug/app-debug.apk
