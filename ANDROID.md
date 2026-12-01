# NoteNest Android অ্যাপ

`android/` ফোল্ডারে একটা TWA (Trusted Web Activity) অ্যাপ আছে। এটা Chrome দিয়ে `https://abusaeed-bd.github.io/notenest/` চালায়, তাই Google Drive লগইন, অফলাইন মোড আর নোটিফিকেশন সব কাজ করে।

## APK পাওয়ার উপায়
1. GitHub-এ **Actions → Build Android APK** খুলুন (`android/` ফোল্ডারে push করলে নিজে থেকেই চলে, অথবা **Run workflow** চাপুন)।
2. বিল্ড শেষ হলে **Releases**-এ `NoteNest-v1.x.apk` পাবেন। ফোনে ডাউনলোড করে ইনস্টল করুন।
3. `.aab` ফাইলটা Play Store-এ আপলোড করার জন্য।

## Address bar লুকানো (ঐচ্ছিক)
অ্যাপের উপরে ছোট একটা URL bar দেখালে, `abusaeed-bd.github.io` নামে একটা রিপো বানিয়ে `android/assetlinks.json` ফাইলটা সেখানে `.well-known/assetlinks.json` হিসেবে রাখুন (সাথে একটা খালি `.nojekyll` ফাইল)। তারপর অ্যাপ আবার খুললে bar চলে যাবে।

## Signing key
`android/notenest.keystore` (password `notenest123`) রিপোতে রাখা হয়েছে যাতে প্রতিটা নতুন APK আগের অ্যাপের উপর আপডেট হয়ে ইনস্টল হয়। শুধু নিজের ব্যবহারের জন্য এটা ঠিক আছে। Play Store-এ দিতে চাইলে নতুন একটা key বানিয়ে GitHub Secrets-এ রাখুন: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` (তখন assetlinks-এর fingerprint-ও বদলাতে হবে)।
