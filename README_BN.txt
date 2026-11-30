Smart Bazar BD - ফোন থেকে GitHub Actions ব্যবহার করে APK বানানোর প্রজেক্ট

ফোনে APK build করার পদ্ধতি:
1. GitHub.com এ অ্যাকাউন্ট তৈরি/লগইন করুন।
2. New repository তৈরি করুন (নাম: SmartBazarBD, Public বা Private)।
3. এই ZIP Extract করে ফোল্ডারের ভেতরের সব ফাইল ও ফোল্ডার GitHub repository-তে আপলোড করুন; .github/workflows/build-apk.yml-ও অবশ্যই আপলোড করবেন।
4. repository-এর Actions ট্যাবে যান, “Build Smart Bazar BD APK” workflow নির্বাচন করুন।
5. “Run workflow” বোতাম চাপুন।
6. build সফল হলে workflow run খুলে নিচের Artifacts থেকে SmartBazarBD-debug-apk ডাউনলোড করুন।
7. ZIP artifact extract করে APK ফোনে ইনস্টল করুন (প্রয়োজনে unknown apps install permission দিন)।

HTML ফাইল app/src/main/assets/index.html-এ আছে। Android WebView-তে HTML চালানো ও gallery file chooser সংযোগ আছে।

নোট: এই workflow/প্রজেক্ট বাস্তব ডিভাইসে এখনও build ও test করা হয়নি। HTML-এর image upload/storage behavior Android WebView-তে যাচাই করা প্রয়োজন। Debug APK test use-এর জন্য; Play Store release-এর জন্য release signing ও অতিরিক্ত পরীক্ষা প্রয়োজন।
