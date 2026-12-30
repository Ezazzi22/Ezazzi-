Ezazzi Offline Order Manager — Android অ্যাপের সোর্স প্রজেক্ট

এটি সরাসরি APK নয়; Android Studio দিয়ে APK তৈরি করার প্রজেক্ট।
১. কম্পিউটারে Android Studio ইনস্টল করুন।
২. এই ZIP ফাইল Extract করে Android Studio-তে ফোল্ডারটি Open করুন।
৩. Gradle Sync শেষ হলে Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।
৪. তৈরি APK পাবেন: app/build/outputs/apk/debug/app-debug.apk
৫. APK ফোনে নিয়ে ইনস্টল করুন। Android অনুমতি চাইলে এই উৎস থেকে ইনস্টল করার অনুমতি দিন।

অর্ডারের তথ্য ফোনের অ্যাপেই সংরক্ষিত থাকবে। অ্যাপের ডাটা ক্লিয়ার বা অ্যাপ আনইনস্টল করলে তথ্য হারাতে পারে। নিয়মিত CSV ব্যাকআপ রাখবেন।

ফোন থেকেই APK বানানোর বিকল্প:
এই প্রজেক্টের .github/workflows/build-apk.yml ফাইল GitHub Actions দিয়ে ক্লাউডে APK বানানোর নির্দেশনা দেয়। GitHub-এ প্রজেক্টের ফাইলগুলো আপলোড করে Actions চালাতে হবে; এরপর Actions-এর Artifacts থেকে APK নামানো যাবে। GitHub অ্যাকাউন্ট ও ইন্টারনেট প্রয়োজন হবে। এই ZIP নিজে APK নয়।
