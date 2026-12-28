# TU TIÊN MOBILE — H5 vertical prototype

## 1) Chạy thử trên máy tính
Cài Node.js 20+. Trong thư mục gốc:
```bash
npm install
```
Tạo `vite.config.js`:
```js
import {defineConfig} from 'vite';
export default defineConfig({root:'www',build:{outDir:'../dist',emptyOutDir:true}});
```
Sau đó:
```bash
npm run build
npx vite --host 0.0.0.0
```
Mở URL được in ra bằng trình duyệt điện thoại.

## 2) Build APK Android
Cài Android Studio (Android SDK + JDK 17) và Node.js.
```bash
npm install
# tạo vite.config.js như trên
npm run build
npx cap add android
npx cap sync android
npx cap open android
```
Trong Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
APK debug thường ở `android/app/build/outputs/apk/debug/app-debug.apk`.

## 3) Chạy server multiplayer thử nghiệm
```bash
cd server
npm install
npm start
```
Server mặc định cổng 3000. Deploy server lên VPS/hosting có HTTPS/WSS; cấu hình URL trong game bằng console:
```js
localStorage.setItem('ttm_server','https://YOUR-DOMAIN');
location.reload();
```
Nếu chạy server cục bộ trên điện thoại, cần dùng IP LAN của máy chủ thay `localhost`.
Android WebView cần kết nối mạng và server phải truy cập được.

## 4) Tình trạng bản này
Đây là vertical-slice prototype: màn hình dọc, bản đồ giả lập 2.5D vẽ bằng Canvas, joystick, auto combat, skill, tu luyện, EXP/cảnh giới, quái và túi đồ mẫu. Server Socket.IO đồng bộ vị trí người chơi cơ bản.
Chưa phải MMORPG thương mại hoàn chỉnh: chưa có tài khoản, lưu dữ liệu database, xác thực, chống gian lận, chat, party/guild, PvP, inventory server-authoritative, map streaming hay art 3D model thật. Multiplayer chỉ hoạt động khi server được deploy và URL server được cấu hình. Không kèm APK đã biên dịch; cần build bằng Android Studio theo hướng dẫn trên.
