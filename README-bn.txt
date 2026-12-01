FINORA - Android-এ ইনস্টল করার ধাপ (শুধু ফোন দিয়েই করা যায়)

ফাইল ৭টা: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, lucide.min.js, xlsx.full.min.js

ধাপ ১: GitHub-এ ফ্রি অ্যাকাউন্ট খোলো (github.com)। New repository দাও, নাম finora, Public।
ধাপ ২: repository-তে Add file > Upload files। ওপরের ৭টা ফাইল একসাথে বেছে নাও (কোনো ফোল্ডারে না, সরাসরি রুটে)। Commit করো।
ধাপ ৩: Settings > Pages > Branch: main, Folder: /(root) > Save। ১-২ মিনিট পর লিংক পাবে: https://তোমার-নাম.github.io/finora/
ধাপ ৪: ফোনের Chrome-এ ওই লিংক খোলো। ৩ ডটের মেনু > "Install app" (বা "Add to Home screen")। হোম স্ক্রিনে Finora আইকন আসবে, ব্রাউজারের বার ছাড়া পুরো স্ক্রিনে খুলবে।
ধাপ ৫ (ডেটা সরানো): এখন যে Finora ব্যবহার করছ (claude.ai লিংক) সেখানে সেটিং > ব্যাকআপ > "ফাইলে সেভ" দাও। নতুন ইনস্টল করা অ্যাপে সেটিং > ব্যাকআপ > "ইমপোর্ট" দিয়ে ওই ফাইলটা বাছো। সব ঠিক আছে দেখার আগে পুরোনোটা মুছো না।
ধাপ ৬ (ঐচ্ছিক, APK ফাইল চাইলে): pwabuilder.com খোলো, ধাপ ৩-এর লিংক দাও, Package for Android বেছে ডাউনলোড করো। APK ইনস্টল করতে ফোনে "unknown sources" অনুমতি লাগবে।

জেনে রাখো:
- তোমার টাকার ডেটা GitHub-এ যায় না, শুধু ফোনের ব্রাউজার স্টোরেজে থাকে। তাই Chrome-এর ডেটা মুছলে বা ফোন হারালে ডেটা যাবে। নিয়মিত ব্যাকআপ ফাইল নাও।
- অ্যাপের কোড GitHub-এ Public থাকবে (ডেটা নয়)।
- নতুন ভার্সিন দিলে sw.js-এর প্রথম লাইনে finora-v1 বদলে finora-v2 করো, নইলে ফোন পুরোনোটা দেখাতে পারে।
