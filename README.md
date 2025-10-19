# রুবেল ল্যান্ড Cad (rubel-land-cad)

এটি একটি সহজ PWA স্টার্টার — বাংলায় UI সহ। APK নয়; ব্রাউজারে ইনস্টলযোগ্য ও অফলাইনে কাজ করবে।

## দ্রুত শুরু (লোকাল)
1. রিপো ক্লোন করুন বা ফাইলগুলো unzip করুন।
2. নোড ইনস্টল থাকলে `npm install` চালান (http-server)।
3. `npm run start` চালিয়ে ব্রাউজারে খুলুন: http://localhost:8080/public/index.html
4. প্রথমবার অনলাইনে খুললে Service Worker ইনস্টল হবে; পরে অফলাইনে কাজ করবে।

## ফাইল স্ট্রাকচার
- public/ - PWA শেল (index.html, manifest, sw)
- src/ - অ্যাপ সোর্স (app.js, styles.css, utils)
- package.json - দ্রুত লোকাল সার্ভার স্ক্রিপ্ট

## ডেমো ফিচার (MVP)
- Polyline আঁকা (ডাবল-ক্লিক করে শেষ করুন)
- Polygon area (shoelace)
- IndexedDB-এ save/load
- Export PNG

## Deploy (GitHub Pages)
- গিট রিপো তৈরি করুন `rubel-land-cad`
- কোড push করুন `main` ব্রাঞ্চে
- GitHub Settings → Pages থেকে `main` branch → `/ (root)` সিলেক্ট করুন
- ইচ্ছা করলে GitHub Actions ও auto-deploy ফ্লো ব্যবহার করতে পারেন (নীচে দেয়া আছে)

## License
MIT
