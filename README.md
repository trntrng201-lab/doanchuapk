# Đoán Chữ Live → APK

APK này là "vỏ" mở game. Game vẫn chạy bằng server Node (`doan-chu-live`) vì phần nhận bình luận/quà TikTok
cần Node.js (thư viện tiktok-live-connector không chạy trực tiếp trong app Android).

## Bước 1 – Chạy server game
**Trên chính điện thoại (Termux, cài từ F-Droid):**
```
pkg update && pkg install nodejs unzip
cd ~/storage/downloads        # (chạy termux-setup-storage trước nếu chưa có)
unzip "ĐOÁN_CHỮ_LIVEE.zip"
cd "ĐOÁN CHỮ LIVEE/doan-chu-live"
rm -rf node_modules && npm install
cp config.example.json config.json   # rồi sửa tiktokUser / eulerApiKey
node server.js
```
**Hoặc trên máy tính:** `npm install` rồi `npm start` (như cũ).

## Bước 2 – Build APK (chọn 1 cách)
### Cách A – Máy tính Windows (cần Node 18+, JDK 17, Android Studio/SDK)
```
cd doan-chu-apk
npm install
npx cap add android
npx cap sync android
cd android
.\gradlew.bat assembleDebug
```
File APK: `android\app\build\outputs\apk\debug\app-debug.apk`

### Cách B – Không cài gì (GitHub Actions)
1. Tạo repo GitHub mới, tải nguyên thư mục `doan-chu-apk` lên (giữ thư mục `.github`).
2. Vào tab **Actions → Build APK → Run workflow**.
3. Xong tải file `doan-chu-live-apk` ở mục Artifacts, giải nén ra `app-debug.apk`.

## Bước 3 – Dùng
Cài APK (cho phép cài từ nguồn không rõ) → mở app → nhập địa chỉ server:
`http://localhost:3000` (server chạy trên điện thoại) hoặc `http://IP-máy-tính:3000` (cùng Wi‑Fi) → Mở game.
Lần sau app tự mở địa chỉ đã lưu sau 3 giây.
