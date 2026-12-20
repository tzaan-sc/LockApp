# 🔐 LockApp – Bảo Vệ Quyền Riêng Tư Khi Đưa Máy Đi Sửa

> Ứng dụng Android Native (Kotlin + Jetpack Compose) giúp bạn **khóa nhanh các ứng dụng nhạy cảm** trước khi bàn giao điện thoại cho thợ sửa, **tự động chụp ảnh camera trước** khi có người chạm mở app bị khóa và **chống gỡ cài đặt trái phép**.

---

## ✨ Tính năng chính

- 🛡️ **Chế độ Sửa máy (1 chạm):** Khóa hàng loạt app nhạy cảm (Zalo, Messenger, Facebook, Ảnh, Tin nhắn, Cài đặt, CH Play…).
- 📸 **Chụp ảnh ngầm camera trước:** Tự động chụp ngay khi có người vừa chạm mở app đang khóa *(không preview, không flash, không tiếng chụp)* và ghi rõ tên app + thời gian trong **Nhật ký xâm nhập**.
- 🔒 **Chống gỡ cài đặt (Device Admin):** Ngăn gỡ LockApp khi chưa nhập đúng mã PIN.
- 🔢 **Bảo mật mở khóa:** Mã PIN mã hóa PBKDF2, bàn phím xáo trộn số (Scramble Pinpad) chống nhìn trộm và hỗ trợ mở khóa vân tay.
- 🔄 **Cập nhật trực tiếp trong app:** Tự kiểm tra, tải và cài đè bản mới từ GitHub Releases mà không mất dữ liệu.
- ⚠️ **Cảnh báo USB Debugging (ADB):** Nhắc tắt gỡ lỗi USB trước khi giao máy.

---

## 📥 Tải & Cài đặt (Lần đầu)

1. Mở trang tải bản mới nhất trên điện thoại Android:
   👉 **[Tải LockApp mới nhất (GitHub Releases)](https://github.com/tzaan-sc/LockApp/releases/latest)**
2. Tải file **`app-release.apk`** (~3,2 MB).
3. Mở file vừa tải → bấm **Cài đặt** *(nếu máy hỏi "Cho phép cài đặt ứng dụng không rõ nguồn gốc", hãy chọn **Cho phép**)*.

---

## ⚙️ Thiết lập lần đầu (chỉ mất 1 phút)

1. Mở **LockApp** → **Tạo mã PIN 4 số** và xác nhận lại.
2. **Cấp 4 quyền bảo vệ** (bấm *Cấp quyền* ở từng mục):
   - **Vẽ đè (Overlay):** Tìm LockApp → gạt Bật.
   - **Trợ năng (Accessibility):** Vào *Ứng dụng đã cài đặt* → chọn LockApp → gạt Bật.
   - **Camera:** Chọn *Cho phép khi dùng ứng dụng*.
   - **Quản trị viên (Device Admin):** Bấm *Kích hoạt*.
3. Bấm **Hoàn tất & Bắt đầu bảo vệ**.

> [!TIP]
> Trong **Cài đặt & Bảo mật**, bạn nên bật thêm **Bỏ qua tối ưu hóa pin** để Android không tự tắt dịch vụ bảo vệ khi chạy nền.

---

## 🔄 Cách cập nhật lên phiên bản mới

**Không cần tải lại từ trình duyệt hay gỡ app cũ** — toàn bộ PIN, danh sách app khóa, quyền đã cấp và nhật ký xâm nhập đều được giữ nguyên:

1. Mở **LockApp** → bấm biểu tượng ⚙️ **Cài đặt** (góc trên bên phải).
2. Kéo xuống mục **Thông Tin Ứng Dụng** → bấm **Kiểm tra cập nhật**.
3. Nếu có bản mới, bấm **Tải & Cập nhật** → chờ tải xong → bấm **Cập nhật**.

*(Nếu lần đầu cập nhật, Android có thể hỏi quyền **Cho phép LockApp cài đặt ứng dụng không rõ nguồn gốc** — chỉ cần bật 1 lần là xong.)*

> [!NOTE]
> **Người từng cài bản local cũ trước `v1.0.1`:** chỉ cần **gỡ bản cũ 1 lần duy nhất** rồi cài bản `v1.0.1` từ GitHub Releases (do đổi sang chữ ký phát hành cố định). Từ `v1.0.2` trở đi bạn cập nhật đè ngay trong app thoải mái!

---

## 📱 Cách dùng hằng ngày

| Thời điểm | Việc cần làm |
|---|---|
| **Trước khi đưa máy đi sửa** | Vào **Quản lý ứng dụng khóa** → chọn app cần khóa (hoặc bấm *Khóa đề xuất*) → quay lại trang chủ gạt **Chế Độ Sửa Máy** sang **BẬT**. |
| **Khi nhận lại máy** | Mở **LockApp** → gạt **Chế Độ Sửa Máy** sang **TẮT** (nhập PIN) → vào **Nhật ký xâm nhập** để kiểm tra ai đã mở app của bạn. |

---

## 🛠️ Dành cho nhà phát triển

- Hướng dẫn phát hành bản mới & cấu hình GitHub Releases: [HDSD/hd update.md](HDSD/hd%20update.md)
- Các cách chạy thử trên máy ảo / Android Studio / máy thật: [HDSD/Cach_Chay_Ung_Dung.md](HDSD/Cach_Chay_Ung_Dung.md)
- Nhật ký hoàn thiện các giai đoạn: [docs/Finish.md](docs/Finish.md)
