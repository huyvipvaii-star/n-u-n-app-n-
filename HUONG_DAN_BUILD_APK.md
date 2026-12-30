# Hướng Dẫn Xuất File .APK Thật — Nấu Nấu Admin

Gói dự án này đã đóng gói sẵn toàn bộ mã nguồn, icon PNG 512px, manifest PWA, cấu hình Capacitor và **GitHub Actions Workflow** tự động biên dịch file `.apk` thật mà không cần cài Android Studio nặng máy!

## Cách 1 — Tự động Build APK miễn phí qua GitHub Actions (Khuyên dùng)
1. Tạo 1 repository mới trên **GitHub.com**.
2. Giải nén file ZIP này và tải toàn bộ file lên repository (bao gồm thư mục `.github/workflows/build-apk.yml`).
3. Vào tab **Actions** trên GitHub → đợi khoảng 3–4 phút để máy chủ biên dịch xong.
4. Nhấn vào mục **Artifacts** → tải trực tiếp file **app-debug.apk** thật về điện thoại Android để cài!

## Cách 2 — Đóng gói nhanh qua PWABuilder (1 phút)
1. Kéo thả thư mục `www/` lên **app.netlify.com/drop** để có đường dẫn HTTPS miễn phí.
2. Mở **pwabuilder.com** → dán link HTTPS → chọn **Package for Stores → Android → Download .APK**.

## Cách 3 — Chạy tại máy bằng lệnh Capacitor
```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
File APK xuất ra tại: `android/app/build/outputs/apk/debug/app-debug.apk`
