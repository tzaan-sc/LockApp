# 🚀 Hướng Dẫn Phát Hành & Cập Nhật LockApp

> Tài liệu gọn nhẹ dành cho **chủ app (dev)** để phát hành bản vá mới lên GitHub Releases — người dùng trên điện thoại chỉ cần bấm **Kiểm tra cập nhật** ngay trong app.

---

## 🧭 Phân biệt nhanh 2 vai

```
[💻 Máy tính - Chủ app]                      [📱 Điện thoại - Người dùng]
Tăng version → push code + tag v1.0.2   ──▶   Mở LockApp → Cài đặt
GitHub Actions tự build & đăng Release        → Kiểm tra cập nhật → Cài đè
```

- **Người dùng (bạn bè / khách):** Không cần biết GitHub, không cần gõ lệnh, không bao giờ mất dữ liệu cũ.
- **Chủ app (bạn):** Chỉ cần thực hiện 3 bước bên dưới khi muốn tung bản mới.

---

## 📦 Quy trình phát hành bản mới (VD: `v1.0.2`)

### Bước 1: Tăng số phiên bản
Mở `app/build.gradle.kts` và tăng 2 dòng sau:

```kotlin
versionCode = 3        // tăng thêm 1 (2 → 3 → 4...)
versionName = "1.0.2"  // tên phiên bản hiển thị
```

### Bước 2: Commit & đẩy code + tag lên GitHub
Mở PowerShell tại `D:\GIT\LockApp` và chạy:

```powershell
git add .
git commit -m "(fix) v1.0.2: Mô tả ngắn gọn thay đổi"
git push origin main

git tag v1.0.2
git push origin v1.0.2
```

*(Mẹo: nếu đang làm việc với AI assistant, bạn chỉ cần nhắn **"tăng version lên 1.0.2 và đẩy release mới"** là xong.)*

### Bước 3: Chờ GitHub Actions build xong (~2–3 phút)
- Theo dõi tiến độ tại: **https://github.com/tzaan-sc/LockApp/actions**
- Khi hiện tích xanh ✅, bản mới sẽ tự xuất hiện tại:
  **https://github.com/tzaan-sc/LockApp/releases/latest**

---

## 🔑 Về "Con Dấu" Ký APK (`release.jks`) & GitHub Secrets

Android chỉ cho phép **cập nhật đè (không mất dữ liệu)** khi bản cũ và bản mới dùng **cùng 1 chữ ký (`release.jks`)**.

### Vị trí các file quan trọng

| Mục đích | Đường dẫn |
|---|---|
| Con dấu ký APK *(đã chặn bởi `.gitignore`)* | `D:\GIT\LockApp\app\release.jks` |
| File APK build trên máy | `D:\GIT\LockApp\app\build\outputs\apk\release\app-release.apk` |
| Cấu hình GitHub Actions | `D:\GIT\LockApp\.github\workflows\release.yml` |
| Đổi `versionCode` / `versionName` | `D:\GIT\LockApp\app\build.gradle.kts` |

### 4 Secrets cần giữ trên GitHub
Đường dẫn: **https://github.com/tzaan-sc/LockApp/settings/secrets/actions**

| Tên Secret | Ý nghĩa |
|---|---|
| `KEYSTORE_BASE64` | Nội dung file `app/release.jks` đã mã hóa Base64 |
| `KEYSTORE_PASSWORD` | Mật khẩu mở file keystore |
| `KEY_ALIAS` | `lockapp` |
| `KEY_PASSWORD` | Mật khẩu alias |

> [!CAUTION]
> **Không commit** `release.jks` hay ghi mật khẩu vào file code/markdown. Hãy sao lưu thêm 1 bản `release.jks` + mật khẩu ở nơi riêng tư (Google Drive cá nhân hoặc USB) phòng khi hỏng ổ cứng / cài lại Windows.

### Lệnh tạo lại `KEYSTORE_BASE64` (khi cần)
```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("D:\GIT\LockApp\app\release.jks")) | Set-Clipboard
```

---

## 🩺 Xử lý sự cố thường gặp

| Tình huống | Nguyên nhân & Cách xử lý |
|---|---|
| **Cài đè bị báo "Xung đột gói / App not installed"** | Bản đang cài trên máy khác chữ ký với bản mới (thường gặp 1 lần duy nhất khi đổi từ bản local cũ sang bản GitHub Releases). Gỡ bản cũ **1 lần** rồi cài bản mới. |
| **App báo `404` khi bấm Kiểm tra cập nhật** | Chưa có Release nào được Publish, hoặc repo đang để **Private**. Chuyển repo sang **Public** để người dùng tải trực tiếp không cần đăng nhập. |
| **GitHub Actions báo lỗi đỏ** | Mở tab **Actions** → bấm vào bước màu đỏ xem log; kiểm tra lại 4 Secrets ký APK đã đủ và đúng tên chưa. |
| **Cần build lại cùng 1 tag (VD: `v1.0.1`)** | Vào **Actions** → chọn lần chạy → bấm **Re-run all jobs** *(hoặc push đè tag mới sau khi sửa workflow)*. |
