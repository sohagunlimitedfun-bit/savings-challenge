# ৩৬৫ দিনের সঞ্চয় চ্যালেঞ্জ

এটি সম্পূর্ণ Android Studio project। `index.html` Android WebView-এর assets-এ রাখা হয়েছে, তাই অ্যাপটি অফলাইনে HTML চালাতে পারবে।

## APK তৈরি
1. GitHub repository-তে এই ফোল্ডারের ভেতরের সব ফাইল ও ফোল্ডার `main` branch-এর root-এ আপলোড করুন।
2. GitHub-এর Actions থেকে `Build 365 Savings Challenge APK` workflow খুলুন।
3. সফল হলে `365-Savings-Challenge-APK` artifact ডাউনলোড করুন।

প্রয়োজনীয় সেটিংস: Android Gradle Plugin 8.7.3, Gradle 8.9, JDK 17, compileSdk 35, minSdk 23।
Application ID: `com.noapara.savings365`
