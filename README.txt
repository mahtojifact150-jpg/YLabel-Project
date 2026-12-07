My Label Maker - Android Studio project

1. Android Studio kholo -> File > Open -> is folder (MyLabelMaker) ko select karo.
2. Gradle sync hone do (internet chahiye).
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. APK milega: app/build/outputs/apk/debug/app-debug.apk

Apna naam badalna ho: app/src/main/AndroidManifest.xml me android:label.
Package/ID badalna ho: app/build.gradle.kts me applicationId (aur namespace).
Icon lagana ho: Android Studio me res folder pe right-click > New > Image Asset.
Font: app/src/main/assets/fonts/abril_fatface_regular.ttf (Abril Fatface, free Google Font).
