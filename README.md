name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: '8.10.2' }
      - run: unzip -o '*.zip'
      - run: gradle assembleRelease --no-daemon
        working-directory: LinguaWorld
      - uses: actions/upload-artifact@v4
        with:
          name: LinguaWorld-APK
          path: LinguaWorld/app/build/outputs/apk/release/*.apk
