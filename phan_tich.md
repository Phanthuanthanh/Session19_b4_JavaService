# BÁO CÁO PHÂN TÍCH RỦI RO VÀ CHIẾN LƯỢC BẢO VỆ REFRESH TOKEN
**Dự án:** Ứng dụng Tài chính Ngân hàng
**Vai trò:** Chuyên gia Bảo mật

---

## 1. Các Kịch Bản Tấn Công Đánh Cắp Refresh Token

Với đặc tính "tuổi thọ dài" (long-lived), Refresh Token là mục tiêu béo bở của hacker. Dưới đây là 3 kịch bản phổ biến nhất mà hệ thống có thể bị xâm nhập:

* **Kịch bản 1: Tấn công Cross-Site Scripting (XSS)**
    * **Cơ chế:** Nếu frontend lưu trữ Refresh Token tại `LocalStorage` hoặc `SessionStorage`, các vùng nhớ này hoàn toàn có thể bị đọc bởi JavaScript. Kẻ tấn công chèn các đoạn mã script độc hại vào hệ thống (thông qua form bình luận, tin nhắn, v.v.). Khi trình duyệt của nạn nhân chạy đoạn mã này, nó sẽ âm thầm trích xuất Refresh Token và gửi về server của hacker.
* **Kịch bản 2: Tấn công Man-in-the-Middle (MITM - Người đứng giữa)**
    * **Cơ chế:** Xảy ra khi người dùng sử dụng mạng Wi-Fi công cộng không an toàn. Nếu ứng dụng không triển khai HTTPS/TLS một cách nghiêm ngặt (hoặc bị hạ cấp kết nối downgrade attack), kẻ tấn công có thể "nghe lén" gói tin mạng, tóm gọn payload chứa Refresh Token trên đường truyền từ Client lên Server.
* **Kịch bản 3: Xâm nhập vật lý hoặc Malware trên thiết bị**
    * **Cơ chế:** Thiết bị người dùng bị nhiễm mã độc (Trojan/Spyware) có khả năng đọc dữ liệu bộ nhớ cục bộ của các ứng dụng, hoặc kẻ gian lấy cắp được thiết bị khi chưa khóa màn hình. Chúng có thể trích xuất trực tiếp Token lưu trong bộ nhớ máy.

---

## 2. Hậu Quả Của Việc Lộ Refresh Token

Trong bối cảnh ứng dụng tài chính ngân hàng, việc lộ Refresh Token gây ra hậu quả tàn khốc:

* **Chiếm đoạt tài khoản (Account Takeover - ATO) thầm lặng:** Trái với việc trộm mật khẩu thường bị người dùng phát hiện ngay, trộm Refresh Token cho phép hacker liên tục sinh ra Access Token mới. Kẻ tấn công có thể núp bóng hợp pháp dưới danh nghĩa nạn nhân trong nhiều ngày, thậm chí nhiều tuần.
* **Vượt qua lớp bảo mật MFA (Xác thực đa yếu tố):** MFA thường chỉ kích hoạt ở bước đăng nhập bằng mật khẩu (nhập OTP). Vì hacker dùng Refresh Token để đổi Access Token trực tiếp qua API, hệ thống sẽ bỏ qua bước hỏi OTP, khiến lớp khiên MFA trở nên vô dụng.
* **Thiệt hại tài chính và rò rỉ dữ liệu:** Kẻ gian có thể đọc số dư, lịch sử giao dịch, hoặc thực hiện các lệnh chuyển tiền trái phép, gây thiệt hại trực tiếp đến uy tín ngân hàng và tài sản khách hàng.

---

## 3. Đánh Giá Hạn Chế Của Cơ Chế Revoke Token Hiện Tại

Cơ chế "Revoke Token" truyền thống (xóa token khỏi DB khi người dùng bấm Đăng xuất) là **chưa đủ mạnh** để đối phó với các cuộc tấn công hiện đại.

* **Tính thụ động (Reactive vs Proactive):** Cơ chế này chỉ hoạt động khi nạn nhân **nhận thức được** mình bị tấn công và chủ động bấm đăng xuất. Trên thực tế, nạn nhân thường không biết token của mình đã bị trích xuất.
* **Lỗ hổng "Cướp cờ" (Race Condition):** Nếu hacker trộm được Refresh Token và gọi API làm mới (đổi lấy cặp token mới) *trước* khi người dùng bấm đăng xuất, hacker sẽ sở hữu Refresh Token thế hệ tiếp theo. Khi người dùng thật bấm đăng xuất, hệ thống xóa token cũ trên máy người dùng, nhưng phiên của hacker vẫn sống nhăn răng do chúng đang cầm token mới.

---

## 4. Đề Xuất Chiến Lược Bảo Vệ Nâng Cao (Advanced Strategies)

Để vá các lỗ hổng trên, hệ thống ngân hàng cần triển khai ngay 3 chiến lược phòng thủ chiều sâu sau:

### Chiến lược 1: Lưu trữ an toàn tuyệt đối với `HttpOnly` SameSite Cookie
* **Giải pháp:** Nghiêm cấm lưu Token ở `LocalStorage`. Trả Refresh Token về Client dưới dạng **Cookie** đi kèm các cờ:
    * `HttpOnly`: Trình duyệt cấm hoàn toàn mã JavaScript đọc cookie này, vô hiệu hóa 100% rủi ro từ kịch bản tấn công XSS.
    * `Secure`: Cookie chỉ được gửi qua kết nối HTTPS (chống MITM).
    * `SameSite=Strict`: Ngăn chặn tấn công giả mạo yêu cầu chéo trang (CSRF).

### Chiến lược 2: Luân chuyển Token (Refresh Token Rotation)
* **Giải pháp:** Áp dụng vòng đời "dùng một lần" cho Refresh Token. Mỗi khi Refresh Token được gửi lên để đổi lấy Access Token mới, server sẽ trả về Access Token mới **KÈM THEO** một Refresh Token mới tinh, đồng thời vô hiệu hóa Refresh Token cũ.
* **Phát hiện sử dụng lại (Automatic Reuse Detection):** Nếu hacker ăn trộm được Refresh Token (thế hệ 1) và dùng nó. Người dùng hợp pháp sau đó vô tình dùng lại chính token thế hệ 1 đó (do bị hacker dùng mất rồi). Server nhận thấy một token "đã bị đổi" lại tiếp tục được gửi lên, lập tức kết luận tài khoản đang bị thỏa hiệp, và sẽ **khóa toàn bộ Chuỗi Token (Token Family)** của tài khoản đó, đá văng cả hacker lẫn người dùng ra ngoài, bắt buộc xác thực lại bằng mật khẩu.

### Chiến lược 3: Phân tích hành vi và Ràng buộc ngữ cảnh (Anomaly Detection & Context Binding)
* **Gắn kết thiết bị (Device/IP Binding):** Lưu trữ Refresh Token đi kèm với địa chỉ IP, User-Agent, hoặc Device ID của phiên đăng nhập ban đầu. Khi token được dùng để làm mới, đối chiếu các thông số này. Nếu một token sinh ra ở Hà Nội nhưng 10 phút sau lại được dùng để xin làm mới ở Mỹ (Impossible Travel), lập tức từ chối và cảnh báo.
* **Bảo mật đường truyền (Transport Security):** Đảm bảo 100% các endpoint liên quan đến Auth đều sử dụng TLS 1.2 trở lên, cấu hình HSTS (HTTP Strict Transport Security) để ngăn chặn các cuộc tấn công hạ cấp giao thức mạng.