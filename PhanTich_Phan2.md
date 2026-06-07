# BÁO CÁO BẢO MẬT: PHẦN 2 - ĐỀ XUẤT CHIẾN LƯỢC BẢO VỆ NÂNG CAO
**Dự án:** Ứng dụng Tài chính - Ngân hàng (Core Banking)  
**Tác giả:** Chuyên gia Bảo mật hệ thống - Rikkei Academy  
**Ngày thực hiện:** 07/06/2026

---

Để tuân thủ nghiêm ngặt quy tắc nghiệp vụ: *"Bảo mật tài khoản người dùng là ưu tiên hàng đầu, phản ứng nhanh chóng với sự cố nhưng không ảnh hưởng tiêu cực đến trải nghiệm của người dùng"*, chúng tôi đề xuất 3 chiến lược bảo vệ tiên tiến áp dụng cho môi trường sản xuất thực tế:

## 1. Lưu trữ an toàn tuyệt đối tại Client (Secure Storage)

Hệ thống bắt buộc phải loại bỏ hoàn toàn việc lưu trữ Refresh Token tại `LocalStorage` hoặc `SessionStorage`. Thay vào đó, áp dụng các tiêu chuẩn lưu trữ sau:

* **Trên nền tảng Web (Browser):** Chuyển sang sử dụng **HTTP-only SameSite Cookies**.
    * **Cờ `HttpOnly`:** Ngăn chặn hoàn toàn mọi đoạn mã JavaScript (bao gồm cả mã độc tấn công XSS) tiếp cận, đọc hoặc chỉnh sửa giá trị của Cookie này.
    * **Cờ `Secure`:** Đảm bảo Cookie chỉ được trình duyệt truyền tải thông qua các kết nối được mã hóa HTTPS, loại bỏ nguy cơ rò rỉ trên đường truyền.
    * **Cờ `SameSite=Strict` hoặc `SameSite=Lax`:** Ngăn chặn triệt để các cuộc tấn công giả mạo yêu cầu chéo trang (CSRF), đảm bảo trình duyệt chỉ đính kèm cookie này khi yêu cầu xuất phát từ chính domain của ngân hàng.
* **Trên nền tảng Di động (Mobile App):** Bắt buộc sử dụng hệ thống lưu trữ bảo mật phần cứng:
    * **iOS:** Lưu trữ trong `Keychain Services`.
    * **Android:** Lưu trữ trong `Android Keystore System` kết hợp mã hóa AES. Không lưu text thuần vào Shared Preferences hay SQLite thông thường.

---

## 2. Cơ chế luân chuyển mã thông báo (Refresh Token Rotation - RTR)

Đây là chiến lược cốt lõi và chủ động nhất để phát hiện hành vi xâm nhập ngay lập tức khi token cũ bị lộ.

### Nguyên lý hoạt động:
Mỗi khi Client gửi một Refresh Token ($RT_1$) lên hệ thống để đổi lấy Access Token mới, máy chủ sẽ vô hiệu hóa ngay lập tức $RT_1$ và trả về một cặp mã hoàn toàn mới: Access Token mới và **Refresh Token mới ($RT_2$)**. Refresh Token liên tục thay đổi sau mỗi lần sử dụng.

### Cơ chế phát hiện và xử lý khi bị lộ (Breach Detection):
Nếu kẻ tấn công lấy cắp được $RT_1$, sẽ xảy ra hiện tượng một trong hai bên (Người dùng hợp pháp hoặc Kẻ tấn công) sử dụng token trước bên còn lại. Khi bên thứ hai gửi lại $RT_1$ lên hệ thống, máy chủ kiểm tra trạng thái và nhận thấy: **$RT_1$ là một token cũ đã từng được sử dụng trước đó**.

> ⚠️ **HÀNH ĐỘNG PHẢN ỨNG KHẨN CẤP (AUTOMATIC REVOCATION):** > Ngay khi phát hiện một Refresh Token cũ trong chuỗi (Token Family) bị tái sử dụng, hệ thống lập tức gắn cờ tài khoản bị xâm nhập. Máy chủ sẽ tự động **HỦY BỎ TOÀN BỘ** các Refresh Token và Access Token hiện tại thuộc chuỗi đó (bao gồm cả token mới nhất $RT_2$ mà kẻ tấn công đang giữ). Đồng thời, ép buộc đăng xuất và yêu cầu người dùng đăng nhập lại từ đầu bằng Username/Password kết hợp OTP để thiết lập chuỗi an toàn mới.

---

## 3. Bảo vệ tầng truyền tải và Kiểm tra ngữ cảnh thiết bị (Contextual Validation)

* **SSL/TLS Pinning (Cho Mobile App):** Nhúng trực tiếp thông tin băm (Fingerprint) của chứng chỉ số Server vào mã nguồn ứng dụng Mobile. Ứng dụng sẽ từ chối kết nối với bất kỳ proxy hay máy chủ trung gian nào không khớp chứng chỉ cấu hình sẵn, bẻ gãy hoàn toàn các cuộc tấn công nghe lén MITM.
* **Ràng buộc ngữ cảnh thiết bị (Token Binding):** Khi cấp Refresh Token, máy chủ sẽ ghi nhận và mã hóa các thông số phần cứng/ngữ cảnh của Client như: `Device ID`, `User-Agent`, `IP Address Range`. Khi yêu cầu cấp mới Access Token, hệ thống sẽ đối chiếu các thông số hiện tại với thông số đã lưu. Nếu phát hiện sự bất khớp, yêu cầu sẽ bị từ chối dù Token có hợp lệ.
* **Phát hiện hành vi bất thường (Anomaly Detection):** Áp dụng thuật toán giám sát vị trí địa lý bất khả thi. Ví dụ: Nếu một Refresh Token gọi làm mới tại địa chỉ IP ở Hà Nội, nhưng chỉ 3 phút sau lại có yêu cầu làm mới từ dải IP của một quốc gia khác, hệ thống sẽ tự động khóa phiên làm việc và gửi thông báo cảnh báo về thiết bị di động chính chủ.

---

## KIẾN NGHỊ LỘ TRÌNH TRIỂN KHAI CHO BAN DỰ ÁN

| STT | Biện pháp bảo mật | Độ ưu tiên | Tác động tới UX | Mục tiêu phòng thủ |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Triển khai **HttpOnly Cookie** (Web) & **Keystore/Keychain** (Mobile). | **Cao nhất** | Không ảnh hưởng | Triệt tiêu 100% rủi ro từ kịch bản tấn công XSS lấy cắp token công khai. |
| 2 | Triển khai **Refresh Token Rotation (RTR)** | **Cao** | Chỉ ảnh hưởng khi có tấn công | Chủ động cô lập, vô hiệu hóa tài khoản ngay khi phát hiện token bị bên thứ hai chiếm đoạt. |
| 3 | Cấu hình **SSL Pinning** và giám sát ngữ cảnh (`Device ID`, `IP`). | **Trung bình** | Không ảnh hưởng | Ngăn chặn tấn công nghe lén (MITM) nâng cao trong môi trường mạng không an toàn. |