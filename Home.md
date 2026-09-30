# Last updated: Sep 30 2026
# Privacy Policy & Terms of Service

---

## PRIVACY POLICY / CHÍNH SÁCH BẢO MẬT

### English Version

**Privacy Policy for FTU Schedule Sync**  
*Last updated: September 10, 2026*

#### 1. Overview
FTU Schedule Sync ("the Extension", "we", "our") is an open-source, client-side browser extension designed to help students synchronize their university class schedules with Google Calendar or export them as standard `.ics` calendar files. We are committed to protecting your privacy. The Extension operates entirely within your browser and does not maintain any external backend servers, databases, or analytics services.

#### 2. Information We Access and How We Use It
* **University Portal Data & Session Information:**
  * To fetch your schedule, the Extension accesses your active session bearer token stored in the browser (`sessionStorage`) when you visit the university portal (`qldt.hcmc.ftu.edu.vn`)[cite: 1, 2].
  * If you choose to use the automated session recovery feature, your Student ID and Password are stored strictly on your local device using `chrome.storage.local`. These credentials are used solely to authenticate directly with the university portal via an internal offscreen document. They are never transmitted to any third-party server.
* **Google Account & Calendar Data:**
  * The Extension uses Google OAuth2 (`launchWebAuthFlow`) to request limited access to your Google Calendar (`calendar.events` scope).
  * We use this access solely to create, update (patch room changes), and deduplicate class events on your designated calendar.
  * We do not read, alter, or delete any personal events unrelated to the university timetable (identified by the `ftu-calendar-sync` private metadata tag).
* **Uploaded Files:**
  * When you drop an Excel timetable file (`Export_TKB.xlsx`), it is parsed locally in browser memory via client-side JavaScript. The file and its contents never leave your device.

#### 3. Data Storage and Security
* **Zero External Transmission:** None of your personal data, credentials, timetable entries, or calendar data are transmitted to any remote developer server or third-party cloud service.
* **Local Storage:** All user preferences (theme, language, auto-sync schedules, and saved portal credentials) are stored exclusively in your browser's local sandbox storage (`chrome.storage.local`).
* **Revoking Access:** You can clear saved portal credentials at any time in the Accounts tab, and you can disconnect Google Calendar or revoke OAuth permissions directly from your Google Account security settings.

#### 4. Third-Party Services
The Extension communicates directly only with:
* The university portal (`https://qldt.hcmc.ftu.edu.vn`) to retrieve schedule arrays[cite: 1].
* Google APIs (`https://www.googleapis.com`) to manage calendar entries.

#### 5. Changes to This Policy
Any future updates to this Privacy Policy will be reflected in the extension's documentation and open-source repository.

---

### Bản Tiếng Việt

**Chính Sách Bảo Mật cho FTU Schedule Sync**  
*Cập nhật lần cuối: Ngày 10 tháng 09 năm 2026*

#### 1. Tổng quan
FTU Schedule Sync ("Tiện ích", "chúng tôi") là tiện ích mở rộng trình duyệt mã nguồn mở, hoạt động hoàn toàn phía máy khách (client-side), được phát triển nhằm hỗ trợ sinh viên đồng bộ thời khóa biểu từ cổng đào tạo với Google Calendar hoặc xuất dưới dạng tệp tin `.ics`. Tiện ích tôn trọng quyền riêng tư của người dùng: toàn bộ quá trình xử lý diễn ra trực tiếp trên trình duyệt của bạn; chúng tôi không sở hữu, vận hành hay gửi dữ liệu đến bất kỳ máy chủ trung gian, cơ sở dữ liệu hoặc công cụ phân tích dữ liệu nào bên ngoài.

#### 2. Dữ liệu chúng tôi xử lý và mục đích sử dụng
* **Dữ liệu Cổng Đào tạo & Phiên làm việc:**
  * Để lấy lịch học, Tiện ích truy xuất mã thông báo phiên làm việc (`access_token`) lưu trữ tại `sessionStorage` của trình duyệt khi bạn đăng nhập vào cổng thông tin đào tạo (`qldt.hcmc.ftu.edu.vn`)[cite: 1, 2].
  * Nếu bạn sử dụng tính năng tự động duy trì phiên đăng nhập, Mã sinh viên và Mật khẩu của bạn được lưu hoàn toàn trên bộ nhớ cục bộ của trình duyệt (`chrome.storage.local`). Thông tin này chỉ dùng để tương tác trực tiếp với form đăng nhập của cổng đào tạo và tuyệt đối không bao giờ được gửi tới bất kỳ bên thứ ba nào.
* **Tài khoản Google & Dữ liệu Google Calendar:**
  * Tiện ích sử dụng giao thức Google OAuth2 (`launchWebAuthFlow`) nhằm xin quyền chỉnh sửa sự kiện lịch (`scope: calendar.events`).
  * Quyền này chỉ được sử dụng để: kiểm tra trùng lịch, thêm các buổi học (bao gồm lịch học chính khóa và lịch học bù) và cập nhật phòng học khi có thay đổi.
  * Tiện ích không đọc, sửa đổi hoặc xóa bất kỳ sự kiện cá nhân nào khác của bạn ngoài các sự kiện do Tiện ích tạo ra (được gắn nhãn định danh riêng `ftu-calendar-sync`).
* **Tệp tin tải lên:**
  * Khi bạn sử dụng tính năng tải tệp Excel thời khóa biểu (`Export_TKB.xlsx`), việc giải mã dữ liệu được thực thi 100% trong bộ nhớ tạm của trình duyệt. Không có dữ liệu tệp tin nào được tải lên máy chủ ngoài.

#### 3. Lưu trữ và Bảo mật Dữ liệu
* **Không lưu trữ máy chủ ngoài:** Tuyệt đối không có bất kỳ thông tin đăng nhập, thời khóa biểu hoặc dữ liệu cá nhân nào được lưu trữ bên ngoài trình duyệt của bạn.
* **Lưu trữ cục bộ:** Mọi cài đặt cá nhân (chế độ sáng/tối, ngôn ngữ, lịch đồng bộ tự động và thông tin tài khoản portal) được lưu trữ an toàn trong sandbox cục bộ của trình duyệt (`chrome.storage.local`).
* **Hủy cấp quyền:** Bạn có thể xóa thông tin đăng nhập đã lưu trong tab Tài khoản bất cứ lúc nào, hoặc thu hồi quyền truy cập Google Calendar trực tiếp từ trang Cài đặt Bảo mật Tài khoản Google của bạn.

#### 4. Dịch vụ Bên thứ ba Liên kết
Tiện ích chỉ gửi yêu cầu mạng trực tiếp đến 2 hệ thống:
* Cổng thông tin đào tạo trường (`https://qldt.hcmc.ftu.edu.vn`) để truy vấn cấu trúc dữ liệu lịch học[cite: 1].
* Hệ thống máy chủ Google APIs (`https://www.googleapis.com`) để thao tác dữ liệu lịch.

---

## TERMS OF SERVICE / ĐIỀU KHOẢN DỊCH VỤ

### English Version

**Terms of Service for FTU Schedule Sync**  
*Last updated: September 10, 2026*

#### 1. Acceptance of Terms
By installing, loading, or using the FTU Schedule Sync browser extension ("the Extension"), you agree to be bound by these Terms of Service. If you do not agree to these terms, please remove the Extension from your browser.

#### 2. Description of Utility
The Extension provides browser-based utilities to help university students:
* Read schedule data directly from active university portal sessions[cite: 1, 2].
* Convert schedule data or local Excel timetable files into `.ics` format.
* Synchronize timetable shifts and makeup classes directly to the user's personal Google Calendar.

#### 3. Fair and Permissible Use
* You agree to use the Extension solely for your personal academic timetable management.
* You are responsible for safeguarding your personal device and any portal credentials saved in the Extension's local storage.
* You acknowledge that the Extension acts strictly as an automated client-side assistant reflecting data provided by your university portal.

#### 4. Disclaimer of Official Affiliation
FTU Schedule Sync is an independent, student-built open-source project. It is **not** an official software application created, maintained, or endorsed by Foreign Trade University or Google Inc. All university trademarks, course names, and institutional logos remain the property of their respective owners.

#### 5. Disclaimer of Warranties and Limitation of Liability
* The Extension is provided "AS IS" and "AS AVAILABLE", without warranties of any kind, whether express or implied.
* While the Extension includes safeguards against event duplication and conflicting periods, the developer is not liable for schedule inaccuracies, missed classes, failed background syncs resulting from expired browser cookies, network downtimes, or alterations made by the university administration.
* Students remain solely responsible for cross-referencing and verifying official schedule changes on the official university portal.

---

### Bản Tiếng Việt

**Điều Khoản Dịch Vụ cho FTU Schedule Sync**  
*Cập nhật lần cuối: Ngày 10 tháng 09 năm 2026*

#### 1. Chấp thuận Điều khoản
Bằng việc cài đặt, nạp tiện ích (load unpacked) hoặc sử dụng tiện ích mở rộng FTU Schedule Sync ("Tiện ích"), bạn đồng ý tuân thủ các Điều khoản Dịch vụ này. Nếu bạn không đồng ý với bất kỳ điều khoản nào, vui lòng gỡ cài đặt Tiện ích khỏi trình duyệt.

#### 2. Mô tả Tiện ích
Tiện ích cung cấp công cụ tự động hóa chạy trên trình duyệt nhằm phục vụ sinh viên:
* Đọc dữ liệu thời khóa biểu trực tiếp từ phiên đăng nhập hợp lệ trên cổng đào tạo của trường[cite: 1, 2].
* Chuyển đổi dữ liệu lịch học hoặc tệp tin Excel thời khóa biểu sang định dạng chuẩn `.ics`.
* Đồng bộ lịch học chính khóa, thông tin phòng học và các buổi dạy bù trực tiếp vào Google Calendar cá nhân.

#### 3. Quy định Sử dụng Hợp lý
* Bạn cam kết sử dụng Tiện ích cho mục đích quản lý lịch trình học tập cá nhân.
* Bạn tự chịu trách nhiệm về việc bảo vệ thiết bị cá nhân cũng như thông tin tài khoản portal được lưu trữ cục bộ trong Tiện ích.
* Bạn hiểu và đồng ý rằng Tiện ích đóng vai trò như một công cụ hỗ trợ người dùng trích xuất dữ liệu do chính cổng đào tạo cung cấp.

#### 4. Tuyên bố Miễn trừ Liên kết Chính thức
FTU Schedule Sync là một dự án tiện ích độc lập của sinh viên và phần mềm mã nguồn mở. Tiện ích **không phải** là sản phẩm phần mềm chính thức do Trường Đại học Ngoại thương hay Google Inc. trực tiếp phát hành, bảo trợ hoặc chứng nhận. Mọi nhãn hiệu, biểu trưng và tên trường thuộc quyền sở hữu của các tổ chức tương ứng.

#### 5. Giới hạn Trách nhiệm & Cảnh báo Trách nhiệm Học tập
* Tiện ích được cung cấp theo nguyên tắc "NGUYÊN TRẠNG" (AS IS), không đi kèm bất kỳ cam kết hay bảo đảm tuyệt đối nào.
* Mặc dù Tiện ích đã tích hợp các cơ chế chống trùng lịch và kiểm tra phòng học, nhà phát triển không chịu trách nhiệm đối với việc sinh viên bị nhầm lịch, trễ giờ học, sự cố đồng bộ do trình duyệt đóng hoặc hết hạn phiên cookie, hoặc các thay đổi biểu mẫu đột xuất từ phía nhà trường.
* Sinh viên luôn có trách nhiệm chủ động đối chiếu và xác minh thông tin giảng dạy chính thức trên cổng thông tin của nhà trường.