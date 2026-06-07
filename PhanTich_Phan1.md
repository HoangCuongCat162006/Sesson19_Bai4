# BÁO CÁO BẢO MẬT: PHẦN 1 - PHÂN TÍCH LOGIC KIẾN TRÚC REFRESH TOKEN
**Dự án:** Ứng dụng Tài chính - Ngân hàng (Core Banking)  
**Tác giả:** Chuyên gia Bảo mật hệ thống - Rikkei Academy  
**Ngày thực hiện:** 07/06/2026

---

## 1. Bối cảnh & Nghiệp vụ Ngân hàng

Trong kiến trúc xác thực của ứng dụng tài chính ngân hàng, hệ thống sử dụng cặp mã thông báo nhằm cân bằng giữa trải nghiệm người dùng (UX) và an ninh bảo mật (Security):
* **Access Token:** Thời gian sống ngắn (Short-lived, ví dụ: 5 - 15 phút) để giảm thiểu thiệt hại tối đa nếu bị lộ.
* **Refresh Token:** Thời gian sống dài (Long-lived, ví dụ: 7 - 30 ngày) giúp người dùng duy trì phiên đăng nhập mà không phải nhập lại mật khẩu/OTP liên tục.

Tuy nhiên, chính đặc tính "tuổi thọ dài" của Refresh Token đã biến nó thành một mục tiêu cực kỳ hấp dẫn đối với kẻ tấn công. Hệ thống ngân hàng đòi hỏi tính toàn vẹn và bảo mật tuyệt đối, do đó một lỗ hổng trong quản lý Refresh Token có thể dẫn đến việc chiếm đoạt tài khoản dài hạn mà không thể phát hiện bằng các biện pháp thông thường.

---

## 2. Kịch bản tấn công đánh cắp Refresh Token

Qua đánh giá kiến trúc, chúng tôi xác định được 3 kịch bản tấn công chính mà hệ thống có nguy cơ đối mặt cao nhất ở phía Client và trên đường truyền:

### Kịch bản 1: Tấn công Cross-Site Scripting (XSS) đánh cắp Token từ bộ nhớ Trình duyệt
* **Nguyên nhân:** Nếu ứng dụng Web lưu trữ Refresh Token tại `LocalStorage` hoặc `SessionStorage`, các token này hoàn toàn có thể bị truy cập bởi bất kỳ đoạn mã JavaScript nào chạy cùng Domain. Kẻ tấn công lợi dụng các lỗ hổng Injection (nhập liệu không được kiểm soát - sanitize tốt) để chèn mã độc JavaScript vào ứng dụng.
* **Cách thức khai thác:** Đoạn mã độc sau khi thực thi ngầm trên trình duyệt của nạn nhân sẽ gọi lệnh `localStorage.getItem('refresh_token')` và lập tức gửi dữ liệu này về máy chủ độc hại của kẻ tấn công (C2 Server).

### Kịch bản 2: Tấn công Nghe lén / Giả mạo giao thức (Man-in-the-Middle - MITM)
* **Nguyên nhân:** Xử lý truyền tải dữ liệu giữa Client và Server không được cấu hình mã hóa nghiêm ngặt hoặc người dùng vô tình truy cập vào mạng Wi-Fi công cộng độc hại do hacker thiết lập.
* **Cách thức khai thác:** Dù hệ thống có chạy HTTPS, nếu phía Client (Mobile App) không cấu hình mã hóa cứng chứng chỉ hoặc cấu hình TLS lỏng lẻo (hỗ trợ các Cipher Suite cũ, lỗi thời), kẻ tấn công có thể ép hạ cấp giao thức (SSL Striping), giả mạo chứng chỉ và chặn bắt gói tin chứa Refresh Token trong Header hoặc Body của Request khi Client gửi yêu cầu lên endpoint `/api/v1/auth/refresh`.

### Kịch bản 3: Lưu trữ không an toàn trên thiết bị Client và Malware nội bộ
* **Nguyên nhân:** Lưu trữ token dưới dạng văn bản thuần túy (Plaintext) hoặc không áp dụng các lớp mã hóa bảo vệ phần cứng của thiết bị di động.
* **Cách thức khai thác:** Trên Web, mã thông báo lưu trong Cookie thông thường (không có cờ bảo vệ). Trên thiết bị di động, ứng dụng lưu trực tiếp vào `SharedPreferences` (Android) hoặc `UserDefaults` (iOS). Khi thiết bị bị Root/Jailbreak hoặc bị nhiễm mã độc (Malware/Trojan), các ứng dụng độc hại khác có quyền đọc bộ nhớ chung sẽ trích xuất tệp cấu hình này để lấy cắp Refresh Token của ứng dụng ngân hàng.

---

## 3. Phân tích hậu quả khi Refresh Token bị lộ

Hậu quả của việc lộ Refresh Token trong một hệ thống tài chính mang tính phá hoại dây chuyền và khó kiểm soát:
* **Duy trì quyền truy cập trái phép vĩnh viễn (Persistence Access):** Kẻ tấn công không cần biết mật khẩu hay mã OTP của nạn nhân. Chỉ cần nắm giữ Refresh Token còn hạn, chúng có thể liên tục tạo ra các Access Token mới để "ký sinh" vào tài khoản của người dùng trong một thời gian dài mà không bị phát hiện.
* **Vượt qua cơ chế xác thực đa yếu tố (MFA Bypass):** Cơ chế MFA (như SMS OTP, Smart OTP) thông thường chỉ kích hoạt tại thời điểm người dùng Đăng nhập (Login). Khi đã có Refresh Token, kẻ tấn công gọi trực tiếp API làm mới hệ thống, bypass hoàn toàn bước kiểm tra MFA tĩnh ban đầu.
* **Trục lợi tài chính và leo thang hành vi trái phép:** Kẻ tấn công tận dụng các Access Token hợp lệ vừa tạo để thăm dò thông tin số dư, thông tin cá nhân (PII), lịch sử giao dịch hoặc thực hiện các lệnh chuyển tiền phi pháp (đối với hạn mức nhỏ không yêu cầu OTP từng giao dịch) hoặc thay đổi thông tin liên lạc nhận OTP nhằm chiếm đoạt tài khoản hoàn toàn.

---

## 4. Đánh giá cơ chế Revoke Token hiện tại (Theo tài liệu gốc)

Cơ chế Revoke Token truyền thống thường dựa trên mô hình: Khi người dùng bấm "Đăng xuất" (Logout) hoặc quản trị viên chủ động hủy phiên, hệ thống sẽ xóa Refresh Token trong cơ sở dữ liệu (Database/Redis) hoặc đánh dấu nó là `is_revoked = true`.

### Hạn chế và điểm yếu cốt tử trong môi trường thực tế:
* **Tính chất phòng thủ thụ động (Passive Defense):** Cơ chế này chỉ hoạt động khi có sự tác động chủ động (người dùng nhận ra tài khoản bị hack và bấm đăng xuất/khóa tài khoản). Trong các cuộc tấn công âm thầm, nạn nhân hoàn toàn không biết token của mình đã bị sao chép, khiến cơ chế Revoke tĩnh trở nên vô dụng.
* **Lỗ hổng "Đua tốc độ" (Race Condition / Front-Running):** Nếu kẻ tấn công lấy được Refresh Token ($RT_1$) và thực hiện yêu cầu cấp mới trước khi người dùng phát hiện. Hệ thống kiểm tra thấy $RT_1$ vẫn hợp lệ nên lập tức cấp lại một cặp token mới ($AT_{mới}$ và $RT_2$). Lúc này kẻ tấn công đã dịch chuyển sang chuỗi token mới ($RT_2$), việc thu hồi hay xóa bỏ $RT_1$ ban đầu hoàn toàn không thể ngăn chặn được kẻ tấn công truy cập tiếp.
* **Hạn chế của Stateless JWT:** Nếu Refresh Token được triển khai dưới dạng Stateless JWT (để tối ưu hiệu năng hệ thống, không truy vấn DB liên tục), hệ thống sẽ không có cách nào thu hồi tức thời token đó trước khi nó tự hết hạn (Expiration Time), trừ khi phải xây dựng một danh sách đen (Blacklist) trên Redis, làm mất đi tính chất gọn nhẹ ban đầu của JWT.