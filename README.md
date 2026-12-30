# ৩৬৫ দিনের সঞ্চয় চ্যালেঞ্জ
Android WebView অ্যাপ। `index.html` অ্যাপের assets-এ লোকালি চলে, তাই মূল চ্যালেঞ্জ অফলাইনে ব্যবহার করা যায়।

## Build
Android Studio-তে প্রজেক্ট খুলে Gradle Sync করুন, তারপর Build > Build APK(s) নির্বাচন করুন।
APK: `app/build/outputs/apk/debug/app-debug.apk`

GitHub-এর `main` branch-এ push করলে Actions workflow Debug APK তৈরি করে `365-Savings-Challenge-APK` নামে artifact আপলোড করবে।

- Android Gradle Plugin 8.7.3
- Gradle 8.9
- JDK 17
- compileSdk 35 / minSdk 23 / targetSdk 35
- Application ID: `com.noapara.savings365`
