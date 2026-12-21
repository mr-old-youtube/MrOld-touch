# 🌟 HƯỚNG DẪN CÀI ĐẶT & SỬ DỤNG THIẾT BỊ TINYTOUCH

Chào mừng bạn đến với **tinyTouch** — Thiết bị xác thực cảm biến vân tay cao cấp mở khóa 1 chạm siêu tốc dành cho hệ điều hành **macOS** (MacBook, Mac mini, Mac Studio, iMac).

Link mua  https://s.shopee.vn/6Akenn3gQu
                                                                      https://shop.mrold.xyz
Hỗ trợ kỹ thuật https://m.me/100194225154263

---

## 🎯 TÍNH NĂNG NỔI BẬT (FIRMWARE v1.2.0)
* 🔐 **Mở kho mật khẩu bằng vân tay với tiện ích tinyTouch Vault (Mới trên v1.2.0):** Tiện ích Chrome dùng tài khoản Bitwarden (hoặc máy chủ tự lưu trữ như Vaultwarden). Khi kho bị khóa, chỉ cần chạm vân tay thay vì gõ mật khẩu chính. Chạy trên Chrome, Edge, Brave cho cả macOS và Windows.
* 🛡️ **Khóa bảo mật sinh trắc học FIDO2 Passkeys (Chuẩn quốc tế):** Tích hợp phần cứng FIDO2 / CTAP2.1 & WebAuthn cao cấp (tương đương YubiKey Bio). Đăng nhập không cần mật khẩu (Passwordless) siêu tốc và an toàn tuyệt đối cho Google, Microsoft, Apple ID, GitHub, Binance, X (Twitter), Bitwarden... Chống tấn công lừa đảo (Phishing-resistant) 100% nhờ xác thực trực tiếp qua cảm biến vân tay phần cứng.
* ⚡ **Mở khóa máy tính 1 chạm siêu tốc:** Chạm nhẹ ngón tay để tự động mở khóa màn hình ngay tức thì trên cả **macOS, Windows và Linux**.
* 🖐️ **Quản lý vân tay trực tiếp 100% trong App:** Xem trạng thái 5 khe vân tay (Slot), đăng ký ngón mới, đăng ký lại hoặc xóa vân tay trực quan ngay trong ứng dụng macOS và Windows mà **không cần truy cập Web Controller**.
* 🌙 **Tự động đánh thức USB Remote Wakeup & DCD Hardware Resume:** Chạm ngón tay khi máy tính đang ngủ sâu (Deep Sleep) hoặc màn hình tắt — chip tự phát xung phần cứng đánh thức màn hình và gõ chuẩn xác toàn bộ mật khẩu trong nháy mắt.
* 🛡️ **Chống dính phím cứng (Shift/Cmd/Alt):** Tự động phát hiện khi tay bạn vô tình tì vào phím Shift, Command hoặc Option trên bàn phím Mac và đợi bạn nhả ra mới gõ pass, chống gõ sai mật khẩu 100%.
* 👁️ **Tự kiểm tra kết quả mở khóa & Stealth LED:** App tự động đối soát cửa sổ màn hình khóa để nhận diện. Đèn LED chỉ sáng phản hồi khi chạm vân tay và tự động tắt hoàn toàn khi ở chế độ chờ.
* 🌐 **Chế độ kép thông minh (Dual-Mode HID + FIDO2):** Hoạt động song song vừa là bàn phím tự gõ mật khẩu thông minh, vừa là USB Security Key FIDO2 mà không cần chuyển đổi phức tạp.
* 🔑 **Tự động điền mật khẩu mọi nơi:** Hỗ trợ đăng nhập linh hoạt vào Apple Passwords, Keychain, Safari, Chrome, 1Password, Bitwarden, ô đăng nhập Admin hệ thống hoặc lệnh `sudo` trong Terminal.
* 🖐️ **Đa tài khoản (5 Ngón tay — 5 Mật khẩu độc lập):** Biến 5 ngón tay thành 5 "chìa khóa" mở 5 tài khoản hoặc dịch vụ khác nhau (Ngón trỏ mở máy, ngón giữa mở Master Password, ngón áp út mở Email/VPN...).
* ⌨️ **Tùy biến phím kết thúc & độ trễ linh hoạt:** Tự do cấu hình phím tự bấm sau khi gõ pass (`Enter`, `Tab`, `None`, hoặc tổ hợp phím kép `enter,space`, `tab,enter`) kèm thời gian chờ tinh chỉnh từ 0 đến 5000ms.
* 💻 **Quản lý linh hoạt đa nền tảng:** Có thể quản lý trực tiếp qua **App macOS / Windows**, qua **Web Controller** (trên Chrome/Edge không cần cài app) hoặc qua **CLI chuyên nghiệp**.
* 🔒 **Bảo mật phần cứng độc lập cấp quân sự:** Toàn bộ dữ liệu mật khẩu và chứng chỉ FIDO2 được mã hóa phần cứng **XTS-AES 256-bit** trong Flash của chip ESP32-S3, chống trích xuất dữ liệu và khóa 2 lớp chống tráo cảm biến. 
* 🔌 **100% Cắm là chạy (Plug & Play):** Thiết bị có chế độ lưu pass on-chip độc lập, cắm sang máy lạ tự gõ mật khẩu mà không cần cài đặt phần mềm.

---

## 🍎 CÁCH 1: SỬ DỤNG ỨNG DỤNG MENU BAR TRÊN MACOS (KHUYÊN DÙNG CHO MAC)
*(Ứng dụng đồ họa chạy nền trên thanh Menu Bar, hỗ trợ mở khóa màn hình kể cả khi Sleep, xác thực sudo, quản lý 5 slot vân tay và bảo vệ chống lộ mật khẩu)*

### 📌 Bước 1: Cài đặt ứng dụng từ file `.dmg`
1. Tải về file [**tinyTouch-macOS.dmg (Bản mới nhất)**](https://github.com/mr-old-youtube/MrOld-touch/releases/latest/download/tinyTouch-macOS.dmg).
2. Nhấp đúp mở file `.dmg` $\rightarrow$ Kéo biểu tượng **`tinyTouch.app`** thả vào thư mục **`Applications`**.

### 📌 Bước 2: Mở ứng dụng và Cấp quyền Trợ năng (Accessibility)
1. Vào thư mục **Applications**, nhấp phải vào `tinyTouch` $\rightarrow$ chọn **Open** $\rightarrow$ chọn **Open** (để macOS cho phép ứng dụng mở lần đầu).
2. Khi mở lên, icon **vòng tròn sinh trắc vân tay** sẽ xuất hiện trên thanh **Menu Bar** (góc trên bên phải màn hình).
3. **Cấp quyền Trợ năng (Bắt buộc để gõ pass vào màn hình khóa):**
   * Vào **Cài đặt hệ thống (System Settings)** $\rightarrow$ **Quyền riêng tư & Bảo mật (Privacy & Security)** $\rightarrow$ **Trợ năng (Accessibility)**.
   * Tìm ứng dụng **tinyTouch** và gạt công tắc sang **BẬT (ON)**.

### 📌 Bước 3: Đăng ký vân tay trực tiếp trong App
1. Cắm thiết bị **tinyTouch** vào cổng USB máy Mac.
2. Bấm vào icon tinyTouch trên Menu Bar $\rightarrow$ chọn **"Quản Lý Vân Tay..."** (hoặc nhấn phím tắt `⌘F`).
3. Cửa sổ Quản Lý Vân Tay sẽ hiển thị trạng thái của cả 5 Slot:
   * Tại **Slot 1 (Ngón trỏ - Mặc định)** hoặc bất kỳ slot nào bạn muốn dùng, bấm nút **"Đăng ký"**.
   * Thiết bị sẽ hướng dẫn bạn bằng thanh tiến trình trực quan:
     * *Chạm nhẹ ngón tay vào cảm biến...*
     * *Nhấc ngón tay ra khỏi cảm biến...*
     * *Chạm lại để lấy đủ góc cạnh vân tay...*
   * Khi hoàn tất, giao diện sẽ cập nhật trạng thái: **`✅ Đã đăng ký`**.
4. *(Tùy chọn: Bạn có thể đăng ký thêm ngón thứ 2, ngón thứ 3 ngay tại cửa sổ này nếu muốn)*.

### 📌 Bước 4: Thiết lập mật khẩu & Ghép đôi an toàn
1. Bấm vào icon tinyTouch trên Menu Bar $\rightarrow$ chọn **"Cài đặt & Mật khẩu..."** (hoặc nhấn phím tắt `⌘,`).
2. **Tại cửa sổ Cài đặt:**
   * **Mục 2 (Mật khẩu mở máy Mac):** Nhập mật khẩu tài khoản macOS của máy Mac hiện tại $\rightarrow$ Bấm **"Lưu Pass"**. *(Mật khẩu được lưu an toàn trong macOS Keychain của riêng bạn)*.
   * **Mục 3 (Ghép đôi bảo mật):** Bấm nút **"⚡ Tạo Mã & Ghép Đôi Tự Động"** $\rightarrow$ Hệ thống tự sinh mã khóa 64 ký tự hex ngẫu nhiên an toàn và hiển thị *"⏳ Đang yêu cầu xác thực vân tay trên tinyTouch..."*.
   * **Chạm vân tay:** Đặt **ngón tay đã đăng ký ở Bước 3** vào cảm biến tinyTouch để xác nhận quyền chủ nhân và hoàn tất ghép đôi.
3. 🎉 **Hoàn tất!** Giờ đây mỗi khi bạn khóa máy (`Cmd + Ctrl + Q`) hoặc máy đang ngủ (Sleep), chỉ cần chạm nhẹ vân tay là máy tự sáng màn hình và mở khóa ngay lập tức!

### 📌 Các tính năng mở rộng trên Menu Bar:
* **Quản Lý Vân Tay (`⌘F`):** Trực tiếp kiểm tra tình trạng 5 ngón tay, đăng ký ngón mới, đăng ký lại hoặc xóa vân tay bất kỳ lúc nào.
* **Xác thực lệnh `sudo` bằng vân tay:** Khi bạn gõ `sudo ...` trong Terminal, app sẽ lắng nghe và bạn chỉ cần chạm vân tay vào tinyTouch là lệnh chạy ngay mà không cần gõ mật khẩu.
* **Bộ lọc ngữ cảnh an toàn (Context Filter):** Tự động phát hiện màn hình khóa hoặc ô mật khẩu an toàn. Nếu bạn chạm vân tay ngoài màn hình Desktop bình thường, app sẽ chặn không gõ ra để chống lộ mật khẩu.
* **Quản lý ghép đôi (`⌘P`):** Cho phép xem danh sách máy Mac đã ghép đôi và xóa quyền các máy cũ trực tiếp từ giao diện.

---

## 🪟 CÁCH 2: SỬ DỤNG ỨNG DỤNG CHO WINDOWS (KHUYÊN DÙNG CHO WINDOWS 10/11)
*(Tích hợp trực tiếp vào màn hình khóa Windows Logon/Lock Screen qua Credential Provider, tự động điền mật khẩu và quản lý vân tay)*

### 📌 Bước 1: Tải và cài đặt
1. Tải về file cài đặt [**tinyTouch-Setup-x64.exe (Bản mới nhất)**](https://github.com/mr-old-youtube/MrOld-touch/releases/latest/download/tinyTouch-Setup-x64.exe).
2. Nhấp đúp vào file `.exe` $\rightarrow$ Chọn cài đặt. Trình cài đặt sẽ tự động:
   * Cài đặt phần mềm vào `C:\Program Files\tinyTouch`.
   * Tự động đăng ký dịch vụ nền **tinyTouch Fingerprint Security Service**.
   * Tích hợp bộ giải mã đăng nhập sinh trắc học **TinyTouchCredentialProvider** vào màn hình khóa Windows.
   * Tạo biểu tượng khay hệ thống (System Tray) tự khởi động cùng Windows.

### 📌 Bước 2: Đăng ký vân tay & Cài mật khẩu mở máy
1. Cắm thiết bị **tinyTouch** vào cổng USB.
2. Mở ứng dụng **tinyTouch** từ biểu tượng vân tay dưới khay hệ thống (góc dưới bên phải màn hình).
3. **Đăng ký vân tay:**
   * Trong giao diện chính, vào mục **"Quản lý vân tay"**.
   * Bấm **"Đăng ký"** tại Slot 1 $\rightarrow$ Đặt và nhấc ngón tay theo thanh tiến trình trên màn hình cho đến khi báo hoàn tất.
4. **Cài mật khẩu mở máy Windows:**
   * Nhập mật khẩu hoặc mã PIN tài khoản Windows của bạn vào ô mật khẩu $\rightarrow$ Bấm **"Lưu mật khẩu"**.
   * Chạm ngón tay vào tinyTouch để xác nhận quyền chủ nhân.

🎉 **Hoàn tất!** Giờ đây mỗi khi bạn khóa máy (`Windows + L`), biểu tượng **tinyTouch Fingerprint** sẽ xuất hiện trên màn hình khóa. Bạn chỉ cần chạm nhẹ ngón tay vào cảm biến là Windows tự mở khóa tức thì!

---

## 🌐 CÁCH 3: CẤU HÌNH NHANH QUA TRÌNH DUYỆT WEB (CHO LINUX & CHẾ ĐỘ THUẦN HID)
*(⚡ 100% Không cần cài phần mềm — Dành cho Linux hoặc người dùng muốn thiết bị tự gõ pass on-chip độc lập)*

Nếu bạn sử dụng **Linux** hoặc trên bất kỳ hệ điều hành nào chỉ muốn dùng chế độ **Tự gõ mật khẩu độc lập trên phần cứng (Standalone HID)**:

### 📌 Bước 1: Cắm tinyTouch vào cổng USB máy tính
* Mọi hệ điều hành sẽ tự động nhận diện thiết bị ngay lập tức (không cần cài thêm driver).

### 📌 Bước 2: Mở Web Controller
* Mở trình duyệt (Google Chrome, Microsoft Edge, Opera, Cốc Cốc) và truy cập:
  👉 **[https://touch.mrold.xyz/](https://touch.mrold.xyz/)**

### 📌 Bước 3: Bấm kết nối thiết bị
1. Bấm nút **"Kết nối thiết bị"** ở góc trên cùng bên phải.
2. Trên cửa sổ popup của trình duyệt, chọn dòng **`tinyTouch`** (hoặc `USB Serial Device / COM...`) $\rightarrow$ Bấm **Connect**.
3. *Giao diện sẽ chuyển sang màu xanh lá báo "Đã kết nối tinyTouch" và hiển thị trạng thái thiết bị.*

### 📌 Bước 4: Đăng ký vân tay & Cài mật khẩu mở máy
1. **Quét vân tay chính (Slot 1):**
   * Bấm nút **"👆 Quét ngón"** tại Slot 1.
   * Đặt ngón tay lên cảm biến $\rightarrow$ Nhấc ra $\rightarrow$ Đặt lại theo hướng dẫn cho đến khi báo `✓ Đã quét vân tay`.
2. **Cài mật khẩu mở máy:**
   * Bấm nút **"🔑 Đặt pass"** tại Slot 1.
   * Nhập mã PIN hoặc mật khẩu của bạn $\rightarrow$ Bấm **"Lưu mật khẩu"**.
   * Chạm nhẹ vân tay vào cảm biến để xác nhận lưu an toàn trực tiếp vào bộ nhớ mã hóa của chip.
3. **Kiểm tra chế độ:**
   * Mặc định thiết bị xuất xưởng đã ở sẵn **🟢 HID Keyboard**. Nếu đang ở PIV, bạn chỉ cần bấm nút **"Chuyển sang HID"**.

🎉 **HOÀN TẤT!** Bây giờ thiết bị đã lưu trữ mật khẩu trực tiếp trên chip. Mỗi khi cắm vào bất kỳ máy tính nào, bạn chỉ cần **chạm nhẹ vân tay** là thiết bị tự động gõ mật khẩu và nhấn Enter mở máy tức thì mà không cần cài thêm bất kỳ phần mềm nào!

---

## 💻 CÁCH 4: CÀI ĐẶT BẰNG CÔNG CỤ DÒNG LỆNH CLI CHO MACOS & LINUX
*(Dành cho lập trình viên hoặc người dùng thích thao tác chuyên nghiệp qua Terminal)*

### 📌 Bước 1: Tải về và giải nén
* 👉 **Link tải bản mới nhất:** [**Tải tinytouch-macos.zip (Bản mới nhất)**](https://github.com/mr-old-youtube/MrOld-touch/releases/latest/download/tinytouch-macos.zip)
* Sau khi tải về, bạn chỉ cần nhấp đúp vào file `tinytouch-macos.zip` để giải nén.

> ⚡ **Cách tải nhanh qua Terminal (Luôn lấy bản mới nhất):**
> ```bash
> curl -LO https://github.com/mr-old-youtube/MrOld-touch/releases/latest/download/tinytouch-macos.zip && unzip -o tinytouch-macos.zip
> ```

---

### 📌 Bước 2: Mở Terminal tại thư mục vừa giải nén
1. Mở ứng dụng **Terminal** trên Mac (nhấn `Command + Space` $\rightarrow$ gõ `Terminal` $\rightarrow$ `Enter`).
2. Gõ chữ `cd ` (có dấu cách ở cuối) rồi **kéo thả thư mục vừa giải nén vào cửa sổ Terminal** $\rightarrow$ nhấn **Enter**.

---

### 📌 Bước 3: Cấp quyền chạy lần đầu (Nếu macOS hiển thị cảnh báo)
Do phần mềm tải từ Internet, bạn dán lệnh sau vào Terminal để mở khóa bảo mật macOS:
```bash
xattr -d com.apple.quarantine ./tinytouch 2>/dev/null || true
chmod +x ./tinytouch
```

---

### 📌 Bước 4: Chạy cài đặt tự động
Cắm thiết bị tinyTouch vào cổng USB và chạy lệnh:
```bash
./tinytouch setup
```
> 💡 **Trình cài đặt sẽ tự động hướng dẫn bạn:**
> 1. Nhận diện kết nối thiết bị tinyTouch.
> 2. Chọn chế độ hoạt động (**HID** - Khuyên dùng hoặc **PIV**).
> 3. Hướng dẫn chạm ngón tay để quét vân tay (Chạm lần 1 $\rightarrow$ Nhấc ra $\rightarrow$ Chạm lần 2).
> 4. Nhập mật khẩu máy Mac để lưu trực tiếp vào chip bảo mật $\rightarrow$ **Xong ngay!**

*(Sau khi cài đặt xong, bạn có thể thoải mái xóa file tải về, thiết bị vẫn hoạt động vĩnh viễn trên máy Mac!)*

---

## 💡 CÁCH SỬ DỤNG HÀNG NGÀY

Bất cứ khi nào máy Mac của bạn hiển thị ô nhập mật khẩu:
1. Đặt ngón tay đã đăng ký lên cảm biến **tinyTouch**.
2. **Tín hiệu đèn LED:**
   * 🟢 **Đèn nháy Xanh lá:** Nhận diện đúng vân tay $\rightarrow$ Tự động điền mật khẩu và ấn Enter mở khóa ngay lập tức!
   * 🔴 **Đèn nháy Đỏ:** Vân tay không khớp hoặc đặt sai ngón $\rightarrow$ Đặt lại đúng ngón tay vào giữa cảm biến.
   * 🌑 **Đèn tắt hoàn toàn:** Trạng thái nghỉ sẵn sàng (không tốn điện, không gây chói mắt).

---

## 🛡️ HƯỚNG DẪN SỬ DỤNG TÍNH NĂNG FIDO2 PASSKEYS

tinyTouch đóng vai trò như một **Khóa bảo mật sinh trắc học FIDO2 cao cấp** (chuẩn CTAP2.1 / WebAuthn, tương tự YubiKey Bio). Bạn có thể đăng nhập vào hàng ngàn dịch vụ lớn (Google, Apple ID, Microsoft, GitHub, Binance, X/Twitter, Bitwarden...) hoàn toàn không cần mật khẩu (Passwordless) và miễn nhiễm với các cuộc tấn công lừa đảo đánh cắp tài khoản (Phishing).

### 1. Đăng ký Passkey cho tài khoản:
1. Đăng nhập vào website hỗ trợ Passkey (ví dụ: Google Account, Microsoft, GitHub, Binance, Bitwarden...).
2. Vào mục **Cài đặt bảo mật (Security Settings)** $\rightarrow$ Tìm mục **"Khóa bảo mật" (Security Key)** hoặc **"Tạo Passkey" (Create Passkey)**.
3. Khi trình duyệt hiển thị hộp thoại yêu cầu xác thực khóa bảo mật $\rightarrow$ **Chạm ngón tay đã đăng ký vào cảm biến tinyTouch**.
4. Đèn LED nháy Xanh lá $\rightarrow$ Trang web báo đã tạo và liên kết Passkey thành công!

### 2. Đăng nhập bằng Passkey (Không cần nhớ hay gõ mật khẩu):
1. Tại trang đăng nhập của website, chọn tùy chọn **"Đăng nhập bằng Passkey"** (Sign in with a Passkey).
2. Khi trình duyệt hiển thị yêu cầu $\rightarrow$ **Chạm ngón tay vào cảm biến tinyTouch**.
3. Thiết bị đối soát vân tay và thực hiện ký số bảo mật phần cứng $\rightarrow$ Bạn được đăng nhập tức thì mà không cần nhập mật khẩu hay mã xác thực 2 bước (2FA OTP)!

### 3. Quản lý Passkeys đã lưu trên thiết bị:
* Truy cập Web Controller tại **[https://touch.mrold.xyz/](https://touch.mrold.xyz/)** bằng Chrome hoặc Edge.
* Bấm **Kết nối thiết bị** $\rightarrow$ Cuộn xuống mục **"Quản Lý Passkeys Đã Lưu (FIDO2)"**.
* Tại đây, bạn có thể:
  * Xem tổng số Passkey đã lưu trữ trên chip.
  * Xem tên miền dịch vụ (Domain/RP ID), tên tài khoản (Username) và số lần đăng nhập (Sign Counter).
  * Xóa từng Passkey riêng lẻ hoặc xóa toàn bộ chỉ với 1 click (yêu cầu chạm vân tay để xác nhận quyền bảo mật).

---

## 🔐 MỞ KHO MẬT KHẨU BẰNG VÂN TAY VỚI TINYTOUCH VAULT (MỚI TRÊN v1.2.0)

**tinyTouch Vault** là tiện ích trình duyệt quản lý mật khẩu, dùng tài khoản **Bitwarden** của bạn (hoặc máy chủ tự lưu trữ như **Vaultwarden**). Kho mật khẩu tự khóa sau một thời gian. Lúc đó bạn chỉ cần **chạm vân tay vào tinyTouch** để mở lại, không phải gõ mật khẩu chính (Master Password).

### 📌 Yêu cầu
* Thiết bị tinyTouch chạy firmware **v1.2.0**. Cập nhật tại [https://touch.mrold.xyz/](https://touch.mrold.xyz/) nếu cần.
* Đã cài **ứng dụng tinyTouch v1.2.0** cho macOS hoặc Windows (xem **Cách 1** hoặc **Cách 2** ở trên) và đã đăng ký vân tay.
* Trình duyệt **Google Chrome, Microsoft Edge hoặc Brave**.

### 📌 Bước 1: Cài tiện ích tinyTouch Vault
1. Mở link Chrome Web Store: 👉 **[Thêm tinyTouch Vault vào Chrome](https://chromewebstore.google.com/detail/bepmfccphemebknfbdjgdoghkimihlfa?utm_source=item-share-cb)**
2. Bấm **"Thêm vào Chrome"** (Add to Chrome) $\rightarrow$ **"Thêm tiện ích"**.
3. Bấm biểu tượng mảnh ghép 🧩 trên thanh công cụ $\rightarrow$ ghim **tinyTouch Vault** cho dễ dùng.

### 📌 Bước 2: Đăng nhập tài khoản
* Đăng nhập bằng email và mật khẩu chính của tài khoản Bitwarden, hoặc bấm **"Đăng nhập bằng mã khoá"** để dùng Passkey (có thể dùng chính tinyTouch làm khóa bảo mật).
* Nếu dùng máy chủ riêng (Vaultwarden): tại màn đăng nhập, ở mục chọn máy chủ, chọn **"tự lưu trữ"** $\rightarrow$ nhập địa chỉ máy chủ của bạn.

### 📌 Bước 3: Bật mở khóa bằng tinyTouch
1. Trong tiện ích, vào **Cài đặt** $\rightarrow$ **Bảo mật tài khoản**.
2. Bấm **"Thiết lập tinyTouch"** $\rightarrow$ nhập mật khẩu chính **một lần duy nhất** để xác nhận.
3. Khi tiện ích báo *"Cảm biến đã sẵn sàng. Chạm tinyTouch ngay."* $\rightarrow$ **chạm ngón tay đã đăng ký** vào cảm biến.
4. 🎉 **Hoàn tất!** Từ giờ khi kho bị khóa, màn hình mở khóa sẽ hiện **tinyTouch ở trên cùng**, ô mật khẩu chính vẫn nằm bên dưới để dùng khi cần.

### 📌 Sử dụng hằng ngày
* Kho bị khóa $\rightarrow$ bấm **"Mở khóa bằng tinyTouch"** $\rightarrow$ **chạm vân tay** là vào kho ngay.
* **Chạm nhầm ngón?** Tiện ích sẽ báo vân tay không khớp và **tự hỏi lại**, bạn chỉ cần chạm lại đúng ngón mà không phải bấm gì thêm.
* Khi tự điền mật khẩu vào trang web mà kho đang khóa, tiện ích cũng có thể mở kho bằng tinyTouch.

### 🛡️ An toàn như thế nào?
* **Mật khẩu chính của bạn không bao giờ được lưu hay gửi đi.** Chìa khóa mở kho được ứng dụng tinyTouch giữ trên máy và chỉ trả ra sau khi bạn chạm đúng ngón tay đã ghép.
* Chìa khóa **tự vô hiệu** khi rút thiết bị, khi máy tính đang khóa, khi đăng nhập Windows bằng tài khoản khác, hoặc khi bộ vân tay trên thiết bị thay đổi (đăng ký lại / xóa ngón). Khi đó bạn chỉ cần mở bằng mật khẩu chính rồi **thiết lập lại tinyTouch** một lần.

### ❓ Xử lý sự cố
* **Báo "tinyTouch chưa mở được kho"?** Kiểm tra ứng dụng tinyTouch đang chạy (biểu tượng trên Menu Bar / khay hệ thống) và thiết bị đã cắm, rồi thử lại.
* **Mới cài ứng dụng mà tiện ích chưa nhận?** Thoát hẳn trình duyệt rồi mở lại.
* **Trên Windows vẫn không thiết lập được?** Mở PowerShell và chạy công cụ chẩn đoán đi kèm bộ cài, rồi gửi kết quả cho bộ phận hỗ trợ:
  ```powershell
  powershell -ExecutionPolicy Bypass -File "C:\Program Files\tinyTouch\diagnose-bitwarden.ps1"
  ```

---

## 🖐️ TÍNH NĂNG ĐẶC BIỆT: GÁN MỖI NGÓN TAY MỘT MẬT KHẨU KHÁC NHAU

Ở chế độ **HID Mode**, tinyTouch cho phép bạn biến 5 ngón tay thành 5 "chìa khóa" mở 5 tài khoản khác nhau:

### 🌟 Ví dụ cách dùng thực tế:
* 👆 **Ngón trỏ (Slot 1):** Mật khẩu mở máy Mac / Windows.
* 🖕 **Ngón giữa (Slot 2):** Master Password của 1Password / Bitwarden / Apple Passwords.
* 💍 **Ngón áp út (Slot 3):** Mật khẩu tài khoản Email / Công ty / VPN.
* 🤙 **Ngón cái (Slot 4):** Mật khẩu Server / SSH / GitHub token.
* 🖐️ **Ngón út (Slot 5):** Mật khẩu ví tiền điện tử (Crypto) hoặc ghi chú bí mật.

### ⚙️ Cách thiết lập thuận tiện:
* **Cách 1: Trực tiếp trong App macOS / Windows (Khuyên dùng):**
  * Trên Mac: Bấm Menu Bar $\rightarrow$ **"Quản Lý Vân Tay..."** (`⌘F`) $\rightarrow$ Bấm **"Đăng ký"** tại Slot tương ứng.
  * Trên Windows: Mở ứng dụng $\rightarrow$ Vào mục **"Quản lý vân tay"** $\rightarrow$ Bấm **"Đăng ký"** tại Slot mong muốn.
* **Cách 2: Trực quan qua Web Controller:**
  * Truy cập [https://touch.mrold.xyz/](https://touch.mrold.xyz/) $\rightarrow$ Kết nối tinyTouch.
  * Bấm **"👆 Quét ngón"** để nạp vân tay cho Slot 2, 3, 4, 5.
  * Bấm **"🔑 Đặt pass"** để lưu trực tiếp mật khẩu độc lập của từng ngón lên chip.
* **Cách 3: Bằng dòng lệnh CLI:**
  1. Xem danh sách 5 khe: `./tinytouch slots`
  2. Đăng ký ngón mới: `./tinytouch enroll 2`
  3. Đặt mật khẩu riêng: `./tinytouch set-password 2`
  4. Xóa mật khẩu riêng: `./tinytouch clear-password 2`

---

## 🔄 HƯỚNG DẪN CHUYỂN ĐỔI CHẾ ĐỘ (HID vs PIV)

tinyTouch hỗ trợ 2 chế độ hoạt động linh hoạt, bạn có thể chuyển đổi bất cứ lúc nào:

### 1. Chế độ HID (Bàn phím tự động gõ — ⭐ Khuyên Dùng)
* **Ưu điểm:** Tự động điền mật khẩu ở **mọi nơi 100%** (Màn hình khóa, Apple Passwords, Cài đặt ứng dụng Admin, Keychain, Safari, Terminal...).
* **Cách chuyển:**
  ```bash
  ./tinytouch mode hid
  ```

### 2. Chế độ PIV (Smart Card chuẩn Apple)
* **Ưu điểm:** Máy Mac nhận diện tinyTouch là Thẻ thông minh SmartCard bảo mật, xác thực qua chứng chỉ mã hóa phần cứng.
* **Hạn chế:** Chỉ hỗ trợ mở khóa màn hình Mac và lệnh `sudo` trong Terminal.
* **Cách chuyển:**
  ```bash
  ./tinytouch mode piv
  ```

---

## ⌨️ TÙY BIẾN PHÍM BẤM KẾT THÚC & ĐỘ TRỄ (POST-KEY & DELAY)

Sau khi gõ xong mật khẩu, tinyTouch có thể tự động gõ thêm phím bấm hoặc chuỗi phím theo ý bạn:

1. **Xem cấu hình phím kết thúc hiện tại:**
   ```bash
   ./tinytouch post-key
   ```
2. **Đổi phím kết thúc (Enter, Tab, Space hoặc Không bấm phím nào):**
   ```bash
   ./tinytouch post-key enter          # Mặc định: Gõ Enter để đăng nhập ngay
   ./tinytouch post-key tab            # Nhấn Tab (chuyển sang ô tiếp theo)
   ./tinytouch post-key none           # Chỉ gõ mật khẩu, không bấm thêm phím nào
   ```
3. **Gõ chuỗi nhiều phím liên tiếp (Tùy biến cao cấp):**
   ```bash
   ./tinytouch post-key enter,space    # Gõ Enter rồi gõ tiếp phím Space
   ./tinytouch post-key tab,enter      # Nhấn Tab chuyển nút rồi nhấn Enter
   ```
4. **Tinh chỉnh thời gian chờ giữa các phím (từ 0 đến 5000 mili-giây):**
   ```bash
   ./tinytouch post-key --delay 200    # Đặt độ trễ giữa các phím là 200ms
   ```

---

## 💻 HƯỚNG DẪN DÙNG TINYTOUCH TRÊN NHIỀU MÁY TÍNH KHÁC NHAU

Bạn có thể dùng **1 chiếc tinyTouch** duy nhất để mở khóa và làm việc trên **nhiều máy tính khác nhau**:

### 🛡️ 1. Khi ở chế độ PIV (Dùng trên nhiều máy Mac):
Do chuẩn bảo mật của Apple, mỗi máy Mac mới cần được cấp quyền ghép đôi (Pair) **đúng 1 lần đầu tiên**:
1. Cắm tinyTouch vào máy Mac mới.
2. Tải và giải nén `tinytouch-macos.zip` trên máy Mac mới.
3. Mở Terminal tại thư mục vừa giải nén và chạy lệnh:
   ```bash
   ./tinytouch add-computer
   ```
   *(Hoặc `./tinytouch pair`)*.
4. Nhập mật khẩu máy Mac mới khi được hỏi để xác nhận cấp quyền.
5. 👉 **Xong!** Từ lần sau cắm vào máy Mac đó, chỉ cần chạm vân tay là máy nhận diện SmartCard và tự động đăng nhập ngay lập tức.
6. **Quản lý danh sách máy tính đã ghép nối:**
   ```bash
   ./tinytouch computers               # Liệt kê hoặc xóa bớt máy Mac đã ghép nối
   ```

### 🔑 2. Tự động xoay chứng chỉ bảo mật (PIV Key Rotation):
* Bạn có thể làm mới cặp khóa mã hóa RSA-2048 trên thiết bị bất cứ lúc nào mà **không cần cài lại firmware**:
  ```bash
  ./tinytouch keys
  ```

### ⌨️ 3. Khi ở chế độ HID (Cắm là dùng trên Mac, Windows, Linux):
* **100% Cắm là nhận (Plug & Play)**: Không cần cài đặt phần mềm hay gõ bất kỳ lệnh nào trên máy tính mới.
* Cắm tinyTouch vào bất kỳ máy Mac, laptop Windows hay PC nào $\rightarrow$ Chạm ngón tay là thiết bị tự động gõ mật khẩu mở máy ngay!

---

## 🔄 HƯỚNG DẪN CẬP NHẬT PHIÊN BẢN MỚI

Khi có bản cập nhật mới, bạn có thể nâng cấp nhanh chóng bằng 1 trong 2 cách sau:

### ⚡ Cách 1: Nâng cấp trực tiếp bằng câu lệnh (Khuyên dùng — 2 giây)
Mở Terminal và gõ:
```bash
tinytouch update
```
Phần mềm sẽ tự động tải bản mới nhất từ GitHub Releases và cài đặt vào máy của bạn.

### 🌐 Cách 2: Cập nhật bằng 1 dòng lệnh Terminal duy nhất (Không cần tải file)
```bash
curl -sL https://github.com/mr-old-youtube/MrOld-touch/releases/latest/download/tinytouch-macos.zip -o /tmp/tinytouch.zip && unzip -qo /tmp/tinytouch.zip -d /tmp/tinytouch_update && /tmp/tinytouch_update/tinytouch --version
```

---

## 📖 BẢNG TRA CỨU CÁC LỆNH QUẢN LÝ THƯỜNG DÙNG

| Thao tác | Câu lệnh trong Terminal (Lưu ý có dấu `./` ở đầu) |
| :--- | :--- |
| **Kiểm tra phiên bản CLI** | `./tinytouch --version` |
| **Cài đặt trọn gói thiết bị** | `./tinytouch setup` |
| **Cập nhật lên bản mới nhất** | `tinytouch update` |
| **Kiểm tra trạng thái thiết bị** | `./tinytouch status` |
| **Thử nghiệm kết nối thiết bị** | `./tinytouch test` |
| **Chuyển sang chế độ tự gõ pass (Khuyên dùng)** | `./tinytouch mode hid` |
| **Chuyển sang chế độ SmartCard** | `./tinytouch mode piv` |
| **Xem 5 khe vân tay & Mật khẩu** | `./tinytouch slots` |
| **Đăng ký thêm ngón tay** | `./tinytouch enroll <1-5>` *(Ví dụ: `./tinytouch enroll 2`)* |
| **Gán mật khẩu riêng cho ngón** | `./tinytouch set-password <1-5>` |
| **Xóa mật khẩu riêng của ngón** | `./tinytouch clear-password <1-5>` |
| **Cấu hình phím bấm kết thúc** | `./tinytouch post-key <enter / tab / enter,space>` |
| **Đổi thời gian trễ giữa các phím** | `./tinytouch post-key --delay <số mili-giây (0-5000)>` |
| **Thêm máy Mac mới (Chế độ PIV)** | `./tinytouch add-computer` *(hoặc `./tinytouch pair`)* |
| **Quản lý máy tính đã kết nối** | `./tinytouch computers` |
| **Làm mới khóa mã hóa PIV** | `./tinytouch keys` |
| **Xem nhật ký hoạt động (Logs)** | `./tinytouch logs` |
| **Xóa 1 ngón tay cụ thể** | `./tinytouch delete <1-5>` |
| **Xóa toàn bộ vân tay** | `./tinytouch delete --all` |
| **Khôi phục cài đặt gốc** | `./tinytouch factory-reset` |

---

## ❓ CÂU HỎI THƯỜNG GẶP & XỬ LÝ SỰ CỐ

#### 1. Lỗi `zsh: permission denied: ./tinytouch`?
> 👉 **Cách sửa:** Gõ lệnh cấp quyền thực thi:
> ```bash
> chmod +x ./tinytouch
> ```

#### 2. Lỗi macOS báo "tinytouch cannot be opened because Apple cannot check it..."?
> 👉 **Cách sửa:** Chạy lệnh bỏ cờ kiểm dịch của macOS:
> ```bash
> xattr -d com.apple.quarantine ./tinytouch
> ```
> *(Hoặc vào **Cài đặt hệ thống** $\rightarrow$ **Quyền riêng tư & Bảo mật** $\rightarrow$ bấm **Open Anyway**)*.

#### 3. Tôi đổi mật khẩu máy Mac thì cần làm gì?
> 👉 Chỉ cần cắm tinyTouch vào máy Mac và chạy lại lệnh:
> ```bash
> ./tinytouch set-password 1
> ```
> Nhập mật khẩu mới là thiết bị sẽ tự động cập nhật ngay trên chip.

#### 4. Thiết bị có lưu mật khẩu của tôi an toàn không?
> 🛡️ **Tuyệt đối an toàn!** Mật khẩu được mã hóa phần cứng chuẩn **XTS-AES 256-bit** trực tiếp trong bộ nhớ Flash của chip. Kể cả khi có người tháo rời cảm biến hoặc can thiệp vật lý cũng không thể đọc trộm được mật khẩu.

