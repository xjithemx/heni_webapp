# 🌿 Góc Bếp Nhà Hení (`heni_webapp`)

> **Ứng dụng Đặt Sữa Hạt Thủ Công Theo Ngày & Đặt Trước Cả Tuần**  
> **Live Web App (GitHub Pages CDN):** [https://xjithemx.github.io/heni_webapp/](https://xjithemx.github.io/heni_webapp/)

---

## 📌 1. TÓM TẮT NHANH DỰ ÁN (PROJECT BRIEF)

**Góc Bếp Nhà Hení** là Website giới thiệu thực đơn sữa hạt tươi nấu mới mỗi ngày kết hợp **Trợ lý Soạn Tin Nhắn Zalo/Messenger 1 chạm**, được thiết kế chuyên biệt cho **mô hình doanh nghiệp 1 người vận hành (Solo-Founder)** với triết lý:
* **Tuân thủ Pháp lý & Giữ nguyên 100% Bản sắc Giao diện**: Giao diện ấm cúng (`#F9F8F6`, `#4F6B4A`, `#C49A45`, `#2C3D29`), cặp font *Playfair Display* & *DM Sans*. Website **không có giỏ hàng và không thanh toán trực tuyến** (`ORDER_MODE: 'chat_template'`), giúp khách chọn vị sữa & độ ngọt để tạo mẫu tin nhắn gửi thẳng shop qua **Zalo / Messenger**.
* **Kiến trúc Hybrid Siêu Tốc (GitHub CDN + Google Sheets DB + Chat Log Auto-Sync)**:
  - Toàn bộ giao diện (`index.html`), cấu hình nhanh (`config.js`) và kho 22 hình ảnh (`images/`) được phục vụ trực tiếp trên **GitHub Pages CDN** (mở trang tức thì trong **0.1 giây**).
  - Chủ tiệm chỉ cần dán mẫu tin nhắn đã chốt trên Zalo/Messenger vào tab **`Chat_Order_Log`**, Google Apps Script (`code.gs`) sẽ tự động phân tích và đồng bộ sang `Orders_Master` & `Fact_Order_Items` để chạy **Báo cáo bếp 21h00** và **Bàn Giao Hàng Shipper (`?view=staff`)**.
* **Quyền riêng tư tuyệt đối (Privacy-First)**: Không lưu thông tin cá nhân của khách hàng vào trình duyệt (`localStorage`).
* **Tự động hóa Bếp 21h00 (Daily Kitchen Dispatch)**: Đúng 21h00 mỗi tối, hệ thống tự động tổng hợp số chai cần nấu cho ngày mai (phân rã theo độ ngọt) + danh sách khách hàng gửi về email quản trị viên bếp.

---

## 📚 2. HỆ THỐNG TÀI LIỆU TRONG REPOSITORY

| File Tài Liệu | Mục Đích Sử Dụng |
| :--- | :--- |
| **[`README.md`](./README.md)** | Tóm tắt nhanh dự án (Project Brief) và lưu trữ **Lịch sử cập nhật chi tiết (Detailed Changelog)** qua từng phiên bản. |
| **[`prd.md`](./prd.md)** | **Product Requirements Document**: Đặc tả toàn diện kiến trúc kỹ thuật, mô hình dữ liệu Google Sheets, luồng nghiệp vụ và đặc tả từng tính năng. |
| **[`usage_guide.md`](./usage_guide.md)** | **Hướng dẫn Vận hành & Quản trị**: Sổ tay cầm tay chỉ việc cho chủ tiệm 1 người (cách sửa menu, dán tin nhắn vào `Chat_Order_Log`, gạch nợ, cập nhật Apps Script). |
| **[`AGENTS.md`](./AGENTS.md)** | **Quy chuẩn bắt buộc cho AI Agents / Developers**: Quy định nguyên tắc thiết kế, bảo vệ kiến trúc và **luật bắt buộc cập nhật đồng thời 3 file (`prd.md`, `usage_guide.md`, `README.md`) sau mỗi lần thay đổi**. |
| **[`config.js`](./config.js)** | File cấu hình nhanh trên GitHub (`ORDER_MODE`, `messengerUrl`, `WEEKLY_BANNER`, `GAS_API_URL`, thực đơn dự phòng). |

---

## 🕒 3. LỊCH SỬ CẬP NHẬT & NÂNG CẤP CHI TIẾT (DETAILED CHANGELOG)

### [v4.0.3] — 2026-12-05: Cập Nhật Pop-up "Bí Kíp Gọi Sữa 3 Giây" (5s) & Lưu Trữ Tuần 2 Lên Google Sheets
- **Nguyên nhân:** Thay thế pop-up Tổng kết tuần 2 bằng thông điệp thân thiện, hóm hỉnh khuyến khích khách chủ động đặt sữa qua Zalo/Messenger (không để lộ bất kỳ thông tin nào về giỏ hàng hay thu thập dữ liệu cũ), đồng thời tăng thời gian đọc lên `5 giây` và bổ sung nút điều hướng trực tiếp.
- **Giải pháp:**
  - Lưu trữ toàn bộ nội dung Tổng kết tuần 2 lên tab `Dim_Config` của Google Sheets với prefix `archive_week2_*` (xóa hoàn toàn nội dung Tuần 2 khỏi [`config.js`](./config.js) và [`index.html`](./index.html)).
  - Cập nhật `WEEKLY_BANNER` trong [`config.js`](./config.js) và fallback trong [`index.html`](./index.html) sang bản **2A** (*"Bí kíp gọi sữa 3 giây"*), tăng `popupDurationMs` lên `5000` (5 giây).
  - Bổ sung bộ nút **`🥛 Chọn món & tạo tin nhắn`** (cuộn xuống `#menu-sang-mai`), **`💬 Zalo ↗`**, **`💙 Messenger ↗`** trong Pop-up và đổi nút mở lại trên Header thành `💌 Hướng dẫn`.
  - Sửa liên kết Zalo OA và Facebook Page trong Footer [`index.html`](./index.html) dùng đúng thuộc tính `socialLinks`.
- **Files thay đổi:** `config.js`, `index.html`, `prd.md`, `usage_guide.md`, `README.md`.

### [v4.0.2] — 2026-12-05: Loại Bỏ Hoàn Toàn Trường Nhập Họ Tên, SĐT & Địa Chỉ Trong Trợ Lý Soạn Tin Nhắn
- **Nguyên nhân:** Đảm bảo website tuyệt đối không thu thập bất kỳ thông tin cá nhân (PII) nào của khách hàng ngay cả dưới dạng tùy chọn cục bộ.
- **Giải pháp:**
  - Ẩn toàn bộ nút chọn khu vực (`AREA_CHIPS`) và các ô nhập `Họ tên`, `SĐT`, `Địa chỉ giao hàng` trong Modal soạn tin nhắn tại [`index.html`](./index.html), chỉ giữ lại duy nhất ô **`Ghi chú cho Bếp`**.
  - Cập nhật `generatedChatMessage` để mẫu tin nhắn chỉ chứa danh sách món tham khảo, tổng số chai/giá tạm tính tham khảo và ghi chú cho bếp (nếu có); thông tin liên hệ & giao nhận được khách hàng trao đổi trực tiếp trong Zalo/Messenger.
- **Files thay đổi:** `index.html`, `prd.md`, `usage_guide.md`, `README.md`.

### [v4.0.1] — 2026-12-05: Hoàn Thiện Tuân Thủ Pháp Lý 2026 (Legal-Safe Showcase & Local-Only Message Helper)
- **Nguyên nhân:** Đối chiếu với **Luật Thương mại điện tử số 122/2025/QH15** (hiệu lực 01/07/2026) và **Nghị định 248/2026/NĐ-CP**, website giới thiệu sản phẩm không có chức năng đặt hàng trực tuyến được miễn thông báo Bộ Công Thương / UBND tỉnh, nhưng vẫn cần công khai minh bạch thông tin liên hệ, chính sách tham khảo, kênh khiếu nại, cam kết bảo mật và tránh mọi ngôn từ/giao diện gây hiểu nhầm là form giao kết hợp đồng trực tuyến.
- **Giải pháp:**
  - Nâng cấp Footer trong [`index.html`](./index.html) (`pb-24` tránh bị thanh nổi che) với khối công khai minh bạch: tên hộ/bếp, khu vực phục vụ (TP.HCM & Bình Dương), Hotline/Zalo/Facebook tiếp nhận phản hồi, chính sách giá tham khảo & giao nhận, cam kết không lưu PII trên trình duyệt/máy chủ web, và tuyên bố miễn trừ đặt hàng trực tuyến.
  - Đổi nhãn nút thanh nổi từ `📝 Soạn & Gửi tin` sang `📝 Tạo mẫu tin liên hệ` và bổ sung thông báo chạy 100% cục bộ trên máy người dùng trong Modal soạn tin nhắn.
  - Làm mềm nhãn Sidebar (`Tra cứu lịch giao & bảng kê tham khảo` / `Tra cứu bảng kê`), giữ nguyên 100% chức năng tra cứu và giao diện `?view=staff`.
- **Files thay đổi:** `index.html`, `prd.md`, `usage_guide.md`, `README.md`.

### [v4.0.0] — 2026-12-05: Chuyển Đổi Sang Trang Giới Thiệu + Trợ Lý Soạn Tin Nhắn Zalo/Messenger & Auto-Sync `Chat_Order_Log`
* **Nguyên nhân & Mục tiêu**: Tuân thủ quy định pháp luật về website giới thiệu sản phẩm (**tuyệt đối không hiển thị giỏ hàng, icon/chữ giỏ hàng hay chức năng đặt hàng/thanh toán trực tuyến trên web**), đồng thời tối ưu tỷ lệ chốt đơn qua kênh chat Zalo/Messenger và giữ nguyên 100% hệ thống hậu cần tự động.
* **Bảo toàn Code Cũ (Zero-Delete Archival — `[LEGACY_CART_V3]`) ([`index.html`](./index.html), [`code.gs`](./code.gs))**:
  - Comment bảo tồn nguyên vẹn (không xóa) toàn bộ nút *Thêm vào giỏ*, `Floating Cart Bar`, `Checkout Modal`, nút `💳 Mã QR` trên Header, state/hàm giỏ hàng cũ và route `processOrder` trong `doPost` dưới thẻ **`[LEGACY_CART_V3]`**.
  - Giữ nguyên 100% giao diện Bàn Giao Hàng (`?view=staff`) và Sidebar `Tra cứu & Giải trí`.
* **Frontend Catalog & Trợ Lý Soạn Tin Nhắn ([`index.html`](./index.html), [`config.js`](./config.js))**:
  - Cập nhật `ORDER_MODE: 'chat_template'` và `SOCIAL_LINKS.messengerUrl` (`https://m.me/61595353216988`) trong [`config.js`](./config.js).
  - Thẻ món chuyển sang **`📝 Chọn vào mẫu tin`** (kèm bộ đếm `− / +` khi đã chọn); bổ sung thanh nổi luôn sẵn sàng **`💬 Hỗ trợ soạn tin nhắn gửi Shop`** kèm gợi ý ưu đãi giao hàng theo số chai (`salesNudgeText`).
  - Modal **`Soạn Tin Nhắn Gửi Góc Bếp Nhà Hení`**: Chọn khu vực 1 chạm (`AREA_CHIPS`), ghi chú tùy chọn (không bắt buộc, không lưu `localStorage`), Live Preview mẫu tin chuẩn có `[sku_id]` và `Tạm tính tham khảo`, cùng 3 nút **`💬 Copy & Mở Zalo`**, **`💙 Copy & Mở Messenger`**, **`📋 Chỉ Copy`**.
* **Backend Parser & Auto-Sync Tab `Chat_Order_Log` ([`code.gs`](./code.gs) & Google Sheets)**:
  - Khởi tạo tab **`Chat_Order_Log`** (10 cột `A..J`: `Channel`, `Raw_Message`, `Customer_Name`, `Customer_Phone`, `Customer_Address`, `Sync_Status`, `Order_ID`, `Verified_Total`, `Sync_Note`, `Synced_At`).
  - Bổ sung menu Google Sheets **`🌿 Bếp Hení` (`onOpen`)**, trigger tự đồng bộ khi dán **`onEditChatOrderLog` (`setupChatOrderSyncTrigger`)**, hàm **`syncChatOrderLogs()`** và parser 3 tầng **`parseChatOrderMessage()`** (bắt `[sku_id]`, fallback fuzzy tên món không dấu kể cả chữ `Đ/đ`, chuẩn hóa độ ngọt `ít đường` / `không đường`, kiểm tra `Dim_Closures`, giá từ `Dim_Menu`, chống trùng đơn trong ngày & `LockService`).

---

### [v3.2.0] — 2026-11-27: Đăng Nhập Tên Ngắn, CRM Khách Bán Thêm & Hybrid Server Sync Bài Post Facebook
* **Đăng nhập Nhân sự bằng Tên ngắn / Username / Email & Phân quyền `Owner` / `Bếp` ([`code.gs`](./code.gs), [`index.html`](./index.html))**:
  - Ô đăng nhập `?view=staff` chuyển sang `type="text"`, cho phép nhập **Tên đăng nhập** (Cột A, VD: `shipper1`), **Tiền tố trước `@`**, **Email**, hoặc **Tên hiển thị** (Cột D, không dấu/có dấu) + **PIN Fail-Closed** (ưu tiên `STAFF_PIN` từ **Apps Script `ScriptProperties`**, fallback `staff_pin` trong `Dim_Config`).
  - Chuẩn hóa vai trò qua `normalizeStaffRole()`: cả `owner` và `Bếp` đều có toàn quyền Chủ tiệm.
* **Lưu Data Khách Mua Lẻ (CRM) trên Khay Sữa Bán Thêm ([`code.gs`](./code.gs), [`index.html`](./index.html))**:
  - Bổ sung 2 ô riêng biệt **`👤 Tên khách`** và **`📞 Số điện thoại`** trên từng dòng món bán thêm; `staffCreateExtraOrder()` lưu sạch vào `Orders_Master` (Cột C, D) và `Fact_Order_Items` (Cột F, G) qua `sanitizeSheetCell()`.
* **Tạm hoãn (On Hold) — Đồng bộ Bài Post Facebook**:
  - Do nền tảng Make.com đang bảo trì (*"new sign-ups are temporarily disabled"*), tạm gỡ phần UI & API đồng bộ bài Facebook khỏi `code.gs`, `index.html`, `config.js` để đảm bảo tính năng 1, 2 và toàn bộ ứng dụng hiện hành vận hành ổn định 100%.

---

### [v3.1.0] — 2026-11-27: Security Hardening (Fail-Closed PIN, Server-Side Pricing, Cache 120s, Anti-Scraping & Anti-Injection)
* **Nguyên nhân & Mục tiêu**: Gia cố toàn diện các bề mặt tấn công tiềm ẩn trên Google Apps Script API và kho mã nguồn mà vẫn giữ nguyên 100% giao diện & luồng vận hành Solo-Operator.
* **Giải pháp Backend & Frontend ([`code.gs`](./code.gs), [`index.html`](./index.html), [`.gitignore`](./.gitignore))**:
  - **`.gitignore`**: Bổ sung quy tắc loại trừ `.env*`, `*.key`, `*.pem`, `credentials*.json`, `.clasp.json`, `node_modules/`, log và file tạm IDE/OS.
  - **Khóa PIN Fail-Closed trên `Dim_Config`**: `verifyStaffToken()` bắt buộc kiểm tra `staff_pin` theo cơ chế **fail-closed** (từ chối nếu thiếu tab `Dim_Config`, lỗi đọc hoặc chưa cấu hình `staff_pin`); `getAppConfig()` tách khỏi `getRawDimConfig()` để lọc bỏ toàn bộ key nhạy cảm (`staff_pin`, `kitchen_emails`, `pin/secret/token/password`) khỏi API công khai `init`; [`index.html`](./index.html) bổ sung ô nhập `staffManualPin`.
  - **Server-Side Pricing trong `processOrder()`**: Đối chiếu từng `skuId` với `Dim_Menu` (`getDimMenuSkuMap`), kiểm tra `active === true`, giới hạn số lượng (`1..100`), ghi đè `name` & `price` từ `Dim_Menu` và tự tính lại `serverTotal` ở phía server.
  - **Cache 120s cho `action=init`**: Dùng `CacheService.getScriptCache()` lưu JSON `init` trong 120 giây (`heni_init_payload_v1`), tự động xóa cache qua `invalidateInitCache()` khi chủ tiệm bật/tắt lịch nghỉ (`staffSaveClosure`, `staffDeleteClosure`) hoặc chạy `clearCacheAndForceAuth()`.
  - **Khóa `searchOrders()` & Chống Injection**: Giới hạn tần suất `30 req/phút` qua `CacheService`, yêu cầu tối thiểu 4 ký tự (tên) / 6+ chữ số (SĐT) / khớp chính xác hoặc 6 số cuối `HN-xxxxxx`, chặn tiền tố chung (`hn`, `hn-`), giới hạn tối đa 5 đơn; bổ sung `sanitizeSheetCell()` chống Google Sheets Formula Injection và `escapeHtml()` chống Email HTML Injection trong `sendOrderEmail()` & `sendDailyKitchenReport()`.

---

### [v3.0.3] — 2026-11-21: Làm Rõ Điều Kiện Hỗ Trợ Phí Ship 5% (Đơn Trên 3 Chai)
* **Đồng bộ điều kiện số lượng trên toàn bộ UI, Email & Tài liệu ([`index.html`](./index.html), [`code.gs`](./code.gs), [`prd.md`](./prd.md), [`usage_guide.md`](./usage_guide.md))**:
  - Bổ sung rõ điều kiện áp dụng hỗ trợ phí ship khu vực khác: **Giảm ngay 5% tổng bill cho đơn trên 3 chai** tại Q.1, 2, 3, 4, 5, Bình Thạnh, Phú Nhuận, Thủ Đức & Đông Hòa, Dĩ An (Bình Dương).

---

### [v3.0.2] — 2026-11-21: Đồng Bộ Xóa Sạch `Orders_Master` & `Fact_Order_Items` Khi Hủy/Xóa Đơn Khay Sữa Dư
* **Nguyên nhân**: Khi hủy đơn bán thêm (`staffCancelExtraOrder`) hoặc xóa món khỏi `ExtraOrder_Log`, bản cũ chỉ đổi chữ sang `Cancelled` / `ExtraOrder_Cancelled` chứ không xóa dòng, khiến 2 tab `Orders_Master` và `Fact_Order_Items` vẫn còn dòng rác.
* **Giải pháp ([`code.gs`](./code.gs) & Google Sheet)**:
  - Cập nhật `staffCancelExtraOrder()` dùng `deleteRow()` (duyệt từ dưới lên) để xóa hẳn dòng đơn bán thêm chưa thu tiền khỏi cả `Orders_Master` và `Fact_Order_Items` (vẫn giữ audit log trong `Tracking`).
  - Cập nhật `staffSaveExtraIntake()` khi xóa món khỏi khay (`qtyReceived = 0`, `soldToday = 0`) tự động dọn sạch mọi dòng `EXTRA_ORDER` đã hủy của món đó trong ngày trên cả 2 tab.
  - Dọn sạch ngay 2 dòng test tồn đọng (`HN-026776`, `HN-056808`) trên Google Sheet thực tế.

---

### [v3.0.1] — 2026-11-21: Xóa Món Nhập Nhầm Khay Bán Thêm, Bộ Chọn Món `taste-v3` & Hỗ Trợ Ship Giảm 5% Tổng Bill
* **Xóa món nhập nhầm khỏi Khay Sữa Bán Thêm ([`code.gs`](./code.gs), [`index.html`](./index.html))**:
  - Cập nhật `staffSaveExtraIntake()` hỗ trợ xóa hẳn dòng trong `ExtraOrder_Log` (`deleteRow`) khi `qtyReceived = 0` và chưa bán chai nào (`sold = 0`).
  - Bổ sung nút **`🗑️ Xóa món`** (khi chưa bán) và nút **`Chốt còn 0`** (khi đã có đơn bán) trên từng dòng của Khay để ngăn tạo đơn ảo do thao tác nhầm.
* **Thiết kế lại Bộ chọn món Khay Sữa Bán Thêm chuẩn `taste-v3` (Operate Mode) ([`index.html`](./index.html), [`code.gs`](./code.gs))**:
  - Thay `<select>` phẳng mặc định bằng **Custom Grouped Dish Picker**: có ô tìm kiếm nhanh, **tự động đưa nhóm *"🌟 Món nấu Hôm nay"* lên đầu**, các ngày còn lại xếp gọn `Thứ 2` $\rightarrow$ `Thứ 7`, sắp xếp theo giá (`25.000đ` / `30.000đ`) dạng `tabular-nums`, loại bỏ em-dash và đảm bảo vùng chạm `>= 44px`.
* **Nâng cấp Chính sách Giao hàng "Khu vực khác" chuẩn Marketing & Sales ([`index.html`](./index.html), [`code.gs`](./code.gs), [`config.js`](./config.js))**:
  - Chuyển từ *"Freeship từ 10 chai"* sang **"Hỗ trợ phí ship: Giảm ngay 5% trên tổng bill"** tại Q.1, 2, 3, 4, 5, Bình Thạnh, Phú Nhuận, Thủ Đức & Đông Hòa, Dĩ An (Bình Dương), kèm lời mời nhắn trực tiếp Zalo [`0834983524`](https://zalo.me/0834983524) để nhận thêm nhiều ưu đãi hấp dẫn hơn (đồng bộ ở Tooltip Liên hệ, Checkout Modal và Email xác nhận đơn).

---

### [v3.0.0] — 2026-11-21: Luồng Sữa Bán Thêm cho Shipper (`ExtraOrder_Log`) & Chống Trùng Mã Đơn
* **Nguyên nhân**: Mỗi ngày bếp nấu dư 3–10 chai ngẫu nhiên để shipper bán thêm dọc đường; chai không dán nhãn nên shipper dễ nhầm món/giá tiền, còn chủ tiệm không đối soát được số chai đã đưa — đã bán — còn lại cuối ngày.
* **Giải pháp Backend ([`code.gs`](./code.gs))**:
  - Tự động khởi tạo tab **`ExtraOrder_Log`** (Grain: `date_iso + sku_id`) lưu số lượng chai nhận trong ngày kèm lịch sử chỉnh sửa (`history_log`).
  - Bổ sung 4 API bảo mật: `staffGetExtraTray`, `staffSaveExtraIntake` (upsert số nhận, chặn chỉnh thấp hơn số đã bán), `staffCreateExtraOrder` (tự tra giá chuẩn từ `Dim_Menu`, ép ngày giao = hôm nay, kiểm tra tồn khay, chống bấm đúp via `requestId`, ghi đủ `Orders_Master` + `Fact_Order_Items` + `Tracking`), và `staffCancelExtraOrder` (hủy đơn chưa thu tiền ở cả Master & `Fact_Order_Items` → `ExtraOrder_Cancelled` và hoàn chai về khay).
  - Gộp `extraTray` vào phản hồi của `staffGetDeliveries` để tải 1 lần trên mạng 4G; loại bỏ đơn `Cancelled` khỏi danh sách giao & KPI.
  - Bổ sung hàm `generateUniqueOrderId()` kiểm tra trùng cột A trong `LockService` cho cả đơn thường và đơn bán thêm.
  - Tách biệt dữ liệu: `sendDailyKitchenReport()` bỏ qua `ExtraOrder` / `ExtraOrder_Cancelled`; `searchOrders()` ẩn đơn `EXTRA_ORDER` trừ khi tra chính xác mã đơn `HN-xxxxxx`.
* **Giải pháp Frontend & Cấu hình ([`index.html`](./index.html), [`config.js`](./config.js))**:
  - Bổ sung cờ bật/tắt `EXTRA_ORDER_ENABLED: true` trong `config.js` (cache-bust `?v=3.0.0`).
  - Thêm khung **"🥛 Khay Sữa Bán Thêm Hôm Nay"** trong `?view=staff` (4 thẻ KPI riêng: *Đã nhận · Đã bán · Còn lại · Đã thu*, form nhận/sửa số chai, danh sách khay kèm nút `+ Tạo đơn bán`, badge `🥛 Bán thêm` và nút `🗑️ Hủy` trên thẻ đơn chưa thu tiền).

---

### [v2.9.1] — 2026-11-21: Tái Cấu Trúc Chính Sách Giao Hàng 3 Tầng (Marketing & Sales Tuning)
* **Đồng bộ Chính sách Giao hàng 3 tầng trên toàn Web App & Email ([`index.html`](./index.html), [`code.gs`](./code.gs))**:
  - **Tầng 1 — Freeship mọi đơn**: Tòa nhà **Sonatus** & **Saigon Trade Center**.
  - **Tầng 2 — Freeship từ 2 chai**: **Bcons City** & bán kính **3km** quanh Bcons City.
  - **Tầng 3 — Khu vực khác**: Giao theo **phí app thực tế** · **Freeship từ 10 chai/ngày** *(tính theo số lượng giao trong cùng 1 ngày)* tại **Q.1, 2, 3, 4, 5, Bình Thạnh, Phú Nhuận, Thủ Đức** & **Đông Hòa, Dĩ An (Bình Dương)**.
  - Bổ sung link mở nhanh **Zalo [`0834983524`](https://zalo.me/0834983524)** trong Tooltip Liên hệ (`sm:w-96`), Checkout Modal và Email xác nhận đơn hàng để khách kiểm tra nhanh khu vực giao hàng.

---

### [v2.9.0] — 2026-11-21: Cập Nhật Slogan "Mỗi Ngày", Chốt Đơn 21h00 (A $\rightarrow$ Z) & Chính Sách Freeship Chuẩn Marketing/Sales
* **Tinh chỉnh thông điệp sản phẩm ("Mỗi sáng" $\rightarrow$ "Mỗi ngày") ([`index.html`](./index.html), [`config.js`](./config.js), [`code.gs`](./code.gs))**:
  - Cập nhật đồng bộ ở Header Tagline, `alt` ảnh Hero, mô tả Lịch Đặt Trước Cả Tuần, footer Weekly Banner và footer Email xác nhận đơn hàng. Giữ nguyên nhãn *"Menu Sáng Mai"* và *"Giao sáng Thứ 2 – Thứ 7"*.
* **Chuyển toàn bộ Logic & Workflow Chốt Đơn từ `20h00` $\rightarrow$ `21h00`**:
  - **Frontend ([`index.html`](./index.html))**: Cập nhật `cutOffPassed = currentHour >= 21`, Header Tagline, Tooltip Liên hệ và Badge `Nhận order trước 21h00`.
  - **Backend & Automation ([`code.gs`](./code.gs))**: Đổi tiêu đề/footer email báo cáo bếp sang `[Bếp Hení 21h00]`, tracking `kitchen_report_21h`, và nâng cấp trigger `setupDaily21hTrigger()` (`.atHour(21)` kèm alias tương thích ngược `setupDaily20hTrigger()`).
* **Nâng cấp Copywriting Chính sách Giao hàng & Freeship ([`index.html`](./index.html))**:
  - Cập nhật đồng bộ ở Tooltip **💬 Liên hệ**, Placeholder ô Địa chỉ nhận hàng và Khung Chính sách Giao hàng trong Checkout Modal: *Freeship 100% tòa nhà Sonatus, Saigon Trade Center và Bcons City (kèm bán kính 3km quanh Bcons City); khu vực khác giao theo phí app thực tế và Freeship ngay cho đơn từ 10 chai tính trong cùng 1 ngày*.

---

### [v2.8.2] — 2026-11-15: Đồng Bộ Nhãn Độ Ngọt Frontend (`Bình thường`, `Ít đường`, `Không đường`) & Tối Ưu Hiển Thị Mobile
* **Đồng bộ từ GitHub & Cập nhật nhãn Frontend ([`index.html`](./index.html))**:
  - Hợp nhất chỉnh sửa thủ công (`6151b07`) và chuẩn hóa 3 mức hiển thị độ ngọt trên giao diện khách hàng thành **`🍯 Bình thường`**, **`🌿 Ít đường`** (`Ít đường (Giảm đường)`), và **`🥥 Không đường`** (`Không đường (100% vị tự nhiên)`).
  - Bổ sung tương thích ngược trong `getSweetnessMeta()` để nhận diện chính xác cả dữ liệu cũ (`ít ngọt` / `không ngọt`) lẫn dữ liệu mới (`ít đường` / `không đường`) khi tra cứu đơn hàng hoặc xem trên Shipper App.
  - Tinh chỉnh kích thước chữ & khoảng đệm nút chọn (`text-[10.5px] sm:text-[11px] whitespace-nowrap`) để không bị cắt chữ (`...`) trên màn hình điện thoại nhỏ.

---

### [v2.8.1] — 2026-11-15: Cập Nhật Mã QR MoMo Mới, Hotline Liên Hệ (`0834983524`) & Chính Sách Giao Hàng Chi Tiết
* **Thay thế ảnh mã QR MoMo mới ([`images/momo.jpg`](./images/momo.jpg), [`config.js`](./config.js), [`index.html`](./index.html))**:
  - Tải ảnh QR MoMo VietQR mới (`IMG_20261115_121543.jpg`) từ Google Drive (`payment/`) và lưu đè chuẩn tên `images/momo.jpg` trên GitHub để tương thích 100% với cấu trúc hiện tại.
  - Bổ sung tham số cache-busting `?v=2.8.1` vào đường dẫn ảnh và `config.js` để trình duyệt khách hàng tải ngay mã QR mới.
* **Cập nhật thông tin liên hệ & Hotline ([`config.js`](./config.js), [`index.html`](./index.html))**:
  - Bổ sung số điện thoại liên hệ chính thức **`0834983524`** vào `SOCIAL_LINKS.contactPhone` và hiển thị trực tiếp trong Tooltip **💬 Liên hệ** (kèm nút gọi nhanh `tel:`).
* **Chi tiết hóa chính sách giao hàng ([`index.html`](./index.html))**:
  - Cập nhật đồng bộ ở cả Tooltip **💬 Liên hệ** và Modal Giỏ hàng / Thanh toán: *"Giao hàng miễn phí 3km quanh Bcons City và Sonatus. Các đơn hàng trên 10 món cho khu vực xa hơn."*

---

### [v2.8.0] — 2026-11-15: Tinh Gọn Đầu Trang (Unified Hero), Pop-up Bản Tin 3.5s & Cụm Hover Tooltip (`taste-v3`)
* **Hợp nhất phần đầu trang & Xóa bỏ nội dung trùng lặp ([`index.html`](./index.html))**:
  - Loại bỏ khối chữ HTML lặp lại (`Góc Bếp Nhà Hení ~ Đong Đầy Yêu Thương ~`) phía trên ảnh `base.jpg`, giữ nguyên tiêu đề nghệ thuật có sẵn trong ảnh và hợp nhất cùng dải 3 cam kết chất lượng thành **1 khối Hero Card thống nhất**, giúp đẩy **Menu Sáng Mai** lên ngay tầm mắt đầu tiên.
* **Chuyển Card Thông Báo Tuần sang Pop-up Tự Tắt Sau 3.5 Giây**:
  - Tự động hiển thị Pop-up thông báo tuần khi mở trang và tự tắt êm ái sau **3.5 giây** kèm thanh tiến trình mảnh.
  - Hỗ trợ tạm dừng đồng hồ khi khách rê chuột đọc kỹ hơn, nút **`✕`** đóng rõ ràng và nút **`💌 Bản tin`** trên thanh đầu trang để mở xem lại bất cứ lúc nào.
* **Cụm Hover Tooltip Tiện Ích Chuẩn `taste-v3` ([`index.html`](./index.html) & [`config.js`](./config.js))**:
  - **`📘 Facebook`**: Rê chuột (hoặc chạm trên mobile) để xem thẻ giới thiệu Fanpage và mở nhanh trang [Facebook Góc Bếp Nhà Hení](https://www.facebook.com/profile.php?id=61595353216988).
  - **`💳 Mã QR`**: Rê chuột xem ngay mã QR MoMo/Ngân hàng và nút Copy để thanh toán hóa đơn tuần nhanh chóng không cần qua giỏ hàng.
  - **`💬 Liên hệ`**: Rê chuột xem thông tin giờ chốt mẻ nấu (`20h00`), Freeship (`Bcons City` & `< 3km`), Hotline (cấu hình tùy chọn trong `Dim_Config`/`config.js`) và nút kết nối nhanh.

---

### [v2.7.0] — 2026-11-15: Tùy Chọn Độ Ngọt Trên Từng Món (End-to-End Flow: Khách $\rightarrow$ Bếp $\rightarrow$ Shipper $\rightarrow$ Data Sheet Monitor)
* **Giao diện Khách hàng ([`index.html`](./index.html))**:
  - Thêm bộ chọn 3 mức độ ngọt ngay trên từng thẻ món ăn (Menu Sáng Mai & Lịch Đặt Trước Cả Tuần): **`🍯 Bình thường`** *(mặc định)*, **`🌿 Ít ngọt`**, và **`🥥 Không ngọt`** *(100% vị tự nhiên)*.
  - Nâng cấp Grain giỏ hàng (`item.id + '_' + date.id + '_' + sweetnessCode`) cho phép khách đặt cùng 1 món trong cùng 1 ngày với nhiều mức độ ngọt khác nhau; đồng thời hỗ trợ chạm đổi nhanh độ ngọt ngay trong Modal Giỏ hàng và hiển thị nhãn độ ngọt khi tra cứu đơn.
* **Bếp 20h00 & Email Xác Nhận ([`code.gs`](./code.gs))**:
  - Email xác nhận đơn hàng gửi khách hiển thị rõ độ ngọt từng món.
  - Báo cáo nấu sữa 20h00 tự động tổng hợp và **phân rã số chai cần nấu theo từng độ ngọt** (*Bình thường | Ít ngọt | Không ngọt*), đồng thời gắn badge nổi bật cạnh tên khách ở danh sách chi tiết và bỏ qua các dòng đơn đã hủy.
* **Bàn Giao Hàng Shipper (`?view=staff`)**:
  - Hiển thị huy hiệu độ ngọt trực quan trên từng món ở danh sách giao ca hôm nay, món giao gộp ca sớm (`Combined Drop`) và lịch trình chi tiết nhiều ngày.
* **Lưu trữ & Theo dõi trên Google Sheets (`Orders_Master` & `Fact_Order_Items`)**:
  - Chuẩn hóa lưu `sweetness` & `sweetnessCode` trong `Raw_JSON_Items` (`Orders_Master`).
  - Chuẩn hóa tiêu đề Cột J (`Feedback`) và bổ sung **Cột K (`Độ Ngọt`)** trên bảng phẳng `Fact_Order_Items` để chủ tiệm theo dõi và lọc dữ liệu khẩu vị khách hàng.

---

### [v2.6.1] — 2026-11-15: Security & Privacy Audit, Loại bỏ Scraper GViz, Ẩn Danh Hóa Khách Hàng (Incognito Masking) & Hỗ trợ Google Sheets Restricted
* **Bảo Mật Cơ Sở Dữ Liệu & Hỗ Trợ Google Sheets Chế Độ Riêng Tư (Restricted Mode)**:
  - Loại bỏ hoàn toàn cơ chế đọc trực tiếp `Orders_Master` qua Google Sheets GViz JSONP trên trình duyệt (`fetchLiveOrdersFromSheet`). Trước đây, nếu bảng tính công khai, kẻ xấu có thể cào toàn bộ danh sách đơn hàng của khách hàng trực tiếp qua URL GViz.
  - Sau khi chuyển dịch sang API Apps Script độc quyền (`searchOrders`), chủ tiệm có thể chuyển Google Sheets sang chế độ **Hạn chế (Chỉ những người được chia sẻ mới có quyền truy cập / Restricted)** mà Web App vẫn hoạt động bình thường 100%, do Google Apps Script thực thi dưới quyền chủ sở hữu (*Execute as: Me*).
* **Cơ Chế Che Giấu Danh Tính Khách Hàng (Incognito Data Masking)**:
  - Khi tra cứu đơn hàng công khai qua `searchOrders`, API tự động mã hóa bảo vệ PII:
    - Họ tên khách hàng được che giấu: `Nguyễn Văn An` $\rightarrow$ `N***** V** A*`.
    - Số điện thoại được ẩn số giữa: `0901234567` $\rightarrow$ `090****567`.
    - Địa chỉ giao hàng thực tế không gửi về client trong API tra cứu công khai.
  - Yêu cầu từ khóa tìm kiếm tối thiểu 3 ký tự và giới hạn tối đa 10 kết quả gần nhất để triệt tiêu nguy cơ brute-force / data harvesting.
* **Bảo Vệ Tài Khoản Bàn Giao Hàng Cho Nhân Viên / Shipper (`?view=staff`)**:
  - Hỗ trợ mã PIN bảo mật `staff_pin` trong tab `Dim_Config` cho hình thức đăng nhập thủ công bằng email, ngăn chặn kẻ lạ mạo danh nhân viên khi chỉ biết địa chỉ email.
  - Loại bỏ trường `createdBy` (email nhân viên) trong API trả về ngày nghỉ lễ/đóng cửa bếp (`getActiveClosures`).
* **Ẩn Danh Hóa 100% Dữ Liệu Mẫu (Sanitize Sample Data)**:
  - Thay thế toàn bộ email cá nhân thực tế, số điện thoại thật và tên khách hàng thực tế trong code và tài liệu bằng danh tính ẩn danh ngẫu nhiên (`bep.heni@example.com`, `0901234567`, `Khách hàng Lan Anh`, `Khách hàng Bình Minh`).

---

### [v2.6.0] — 2026-11-10: Nâng cấp Toàn Diện Đơn Tuần Đa Ngày (Multi-Day), Giải quyết Grain Mismatch & Hỗ trợ Giao Gộp Ca Sớm (Combined Drop)
* **Bối cảnh & Vấn đề nghiệp vụ (Grain Mismatch)**:
  - Khách hàng thường đặt combo cả tuần (Weekly Pre-order, ví dụ: Thứ 2, Thứ 3, Thứ 4).
  - Trước đây, khi Shipper bấm "Đã giao" hoặc "Đã thu tiền" cho ngày Thứ 2, hệ thống ghi đè toàn bộ đơn thành `Đã giao` hoặc `Paid` trên `Orders_Master`. Hậu quả: Sang ngày Thứ 3, Bếp và Shipper khác tưởng đơn đã xong hoặc tiền đã thu đủ $\rightarrow$ Nguy cơ giao sót món, thất thoát doanh thu hoặc giao lặp.
  - Khách muốn giao luôn món Thứ 3 vào sáng Thứ 2 (Giao gộp ca sớm): Shipper không có cách nào đánh dấu giao trước món Thứ 3, dẫn đến sáng Thứ 3 Bếp vẫn nấu dư và Shipper mang đi giao lần 2.
* **Giải pháp Kỹ thuật & Data Contract Chuẩn hóa**:
  - Bảo toàn nguyên vẹn cấu trúc 15 cột trên `Orders_Master` của Google Sheets (không tạo thêm cột thừa).
  - Chuẩn hóa cấu trúc chuỗi tự mô tả tiến độ (Self-describing Progress String):
    - **Cột L (`delivery_status`)**: Phản ánh chính xác tiến độ: `Đang giao (2/4 ngày: 16-11, 17-11-gộp16-11)` $\rightarrow$ `Đã giao (Hoàn tất 4/4 ngày)`.
    - **Cột M (`delivered_at`)**: Nhật ký thời gian từng ca: `16-11: 16/11 06:45 | 17-11: 16/11 06:45 (gộp 16-11)`.
    - **Cột N (`delivered_by`)**: Nhật ký người giao từng ca: `16-11: Hoàng | 17-11: Hoàng (gộp 16-11)`.
    - **Cột K (`Status`)**: Hỗ trợ thu tiền linh hoạt: `Paid` (nếu chuyển khoản trước trọn đơn) hoặc `Đã thu 100.000đ/230.000đ (16-11+17-11)` (nếu thu tiền mặt từng ca).
* **Cải tiến Trải nghiệm Rider App (`?view=staff`)**:
  - Khung thông minh **Giao gộp ca tiếp theo**: Shipper có thể chọn gộp ca tương lai (Thứ 3, Thứ 4) vào sáng hôm nay; danh sách món và số tiền thu tự động cộng dồn theo thời gian thực.
  - Nút thu tiền linh hoạt: Cho phép chọn **Thu ca hôm nay (XX.XXXđ)** hoặc **Khách trả trọn đơn (YY.YYYđ)**.
  - Tự động nhận biết ca đã giao sớm: Khi mở app vào ngày hôm sau, món đã được giao gộp từ hôm trước sẽ tự động nằm ở tab "Đã giao" với huy hiệu tím `⚡ Đã giao sớm (gộp ca)` $\rightarrow$ Bếp không nấu dư, Shipper không giao lặp!
  - Chế độ **Tất cả đơn**: Gom nhóm gọn gàng 1 thẻ duy nhất cho mỗi đơn hàng kèm thanh tiến độ và danh sách mở rộng lịch trình từng ngày.

### [v2.5.2] — 2026-11-09: Sửa lỗi Lọc Ngày Giao Hàng Shipper (Khớp YYYY-MM-DD với nhãn Thứ x DD-MM)
* **Nguyên nhân không hiển thị đơn hôm nay**:
  - Ô chọn ngày gửi định dạng `YYYY-MM-DD` (ví dụ: `2026-11-10`), trong khi cột `Raw_JSON_Items` trên Google Sheets lưu ngày giao dạng chuỗi `Thứ 3 (10-11)`.
  - Hàm so khớp chuỗi trước đó `dLabel.includes(targetDate)` trả về `false` do không cùng định dạng, dẫn đến danh sách trả về 0 đơn.
* **Khắc phục triệt để**:
  - Cập nhật `code.gs`: Tự động phân tách `YYYY-MM-DD` thành tập hợp các token tìm kiếm: `DD-MM` (`10-11`), `DD/MM` (`10/11`), `D-M` (`10-11`). Khớp chính xác 100% với nhãn ngày giao của từng món trong đơn.
  - Cập nhật `index.html`: Bổ sung nút **Tất cả đơn** trên thanh chọn ngày để Shipper có thể chuyển nhanh giữa Xem hôm nay / Xem ngày mai / Xem toàn bộ đơn.

### [v2.5.1] — 2026-11-09: Bổ sung Cổng Fallback GET cho Staff API & Khắc phục Lỗi Cũ Deploy GAS
* **Hiện tượng**: Shipper đăng nhập email gặp thông báo `Unknown action` do bản triển khai cũ của Google Apps Script chưa cập nhật các hàm xử lý mới của v2.5.0.
* **Cải tiến & Khắc phục**:
  - Bổ sung cả 2 phương thức POST và GET trong `code.gs` (`?action=staffWhoAmI`, `?action=staffGetDeliveries`).
  - Cập nhật `index.html`: Tự động fallback sang GET nếu POST gặp thông báo `Unknown action`.
  - Hướng dẫn rõ ràng quy trình Deploy tạo Version mới trên Google Apps Script.

### [v2.5.0] — 2026-11-09: Triển khai Bàn Giao Hàng Shipper (?view=staff) & Quản lý Bật/Tắt Menu / Lịch Tạm Nghỉ Quán (Dim_Closures)
* **Tính năng 1: Bàn Giao Hàng Cho Shipper & Bếp (`?view=staff`)**:
  - Shipper và chủ tiệm có thể truy cập qua URL `?view=staff` hoặc bấm nút ở chân trang web app.
  - Bảo mật cấp doanh nghiệp: Đăng nhập bằng Google Identity Services (GIS) OAuth hoặc xác thực Email trực tiếp đối chiếu với danh sách nhân sự tại tab `Staff` trên Google Sheets. Chỉ tài khoản có cờ `active: TRUE` mới được phép truy cập và xem thông tin giao hàng.
  - Giao diện tối ưu di động: Xem danh sách đơn giao theo ngày (Hôm nay / Ngày mai / Tùy chọn ngày), xem tổng đơn, tổng chai sữa, số tiền thu và địa chỉ giao hàng.
  - Thao tác nhanh tiện lợi: Gọi điện thoại trực tiếp (`tel:`), chat Zalo 1 chạm (`zalo.me/`), mở địa chỉ trên Google Maps.
  - Tương tác thời gian thực: Nút bấm **🚚 Đã giao xong** (ghi nhận thời gian và người giao vào Cột L `delivery_status`, Cột M `delivered_at`, Cột N `delivered_by`, kèm đồng hồ đếm ngược **10 giây Hoàn tác** nếu bấm nhầm); Nút **💵 Đã thu tiền mặt** (cập nhật Cột K `Status = Paid`).
* **Tính năng 2: Quản lý Bật/Tắt Menu & Lịch Tạm Nghỉ Quán (`Dim_Closures`)**:
  - Hỗ trợ chủ tiệm thiết lập lịch nghỉ tạm thời (theo Thứ trong tuần hoặc khoảng ngày cụ thể).
  - Khách hàng khi vào Web App vào ngày nghỉ: Vẫn xem được giao diện menu nguyên bản nhưng thấy banner thông báo ấm áp `🌿 Ngày này quán tạm nghỉ: [Lời nhắn]`, các món ăn được làm mờ nhẹ và nút thêm vào giỏ được chuyển thành trạng thái vô hiệu hóa `Tạm ngưng nhận đơn`. Lịch đặt trước cả tuần hiển thị nhãn `Nghỉ` trực quan.
  - Tự động hóa: Báo cáo nấu sữa 20h00 tự động kiểm tra lịch nghỉ ngày mai để gửi thông báo bếp nghỉ thay vì báo cáo sản xuất.
  - Chủ tiệm có quyền tạo lịch nghỉ hoặc bấm **Mở lại menu ngay** trực tiếp trên tab Shipper (nếu có role `owner`) hoặc qua tab `Dim_Closures` trên Google Sheets.
* **Chuẩn hóa Cơ sở Dữ liệu & An toàn Dữ liệu**:
  - Chuẩn hóa 15 cột `Orders_Master` (A..O): Cột J `owner note`, Cột K `Status`, Cột L `delivery_status `, Cột M `delivered_at`, Cột N `delivered_by`, Cột O `delivery_iso `.
  - Loại bỏ hoàn toàn mảng `FALLBACK_ORDERS` chứa thông tin khách hàng trong `config.js` và `index.html`, triệt tiêu rủi ro lộ lọt PII.
* **File thay đổi**: `code.gs`, `index.html`, `config.js`, `prd.md`, `usage_guide.md`, `README.md`.

---

### [v2.5.0-plan] — 2026-11-09: Cập nhật Kế hoạch theo Cấu trúc Cột Thực tế trên Sheet & Đã kết nối Web App (`GAS_API_URL`)
* **Hiện trạng thực tế cập nhật**:
  - `GAS_API_URL` đã được chủ tiệm kết nối thành công trên GitHub (`AKfycbylsdv.../exec`). Đơn hàng thực tế trong ngày (`HN-238080`, `HN-446049`, `HN-146858`) đã chạy thẳng vào Google Sheets.
  - Tab `Dim_Closures` (Lịch nghỉ) và tab `Staff` (Danh sách shipper) đã được tạo sẵn trên Google Sheets.
  - Cột `Orders_Master` đã được chuẩn hóa chính xác: **J: owner note**, **K: Status** (gạch nợ), **L: delivery_status **, **M: delivered_at**, **N: delivered_by**, **O: delivery_iso **.
* **Đã cập nhật**: Điều chỉnh artifact kế hoạch, `prd.md` và `usage_guide.md` khớp 100% với tên cột trên Sheet của chủ tiệm.
* **File thay đổi**: `prd.md`, `usage_guide.md`, `README.md`.

---

### [v2.4.2] — 2026-11-08: Rà soát Quy trình Gửi Email Xác nhận Đơn Hàng & Cảnh báo `GAS_API_URL`
* **Nguyên nhân không nhận được email ở đơn test**:
  - Web App đang chạy tĩnh trên GitHub Pages (`xjithemx.github.io/heni_webapp`). Do biến `GAS_API_URL` trong `config.js` đang để trống, hàm `submitOrder` trong `index.html` rơi vào nhánh mô phỏng (simulation fallback). Đơn hàng chưa từng được gửi về Google Apps Script (`code.gs`), nên `Orders_Master` không ghi nhận đơn mới và `MailApp.sendEmail()` chưa được kích hoạt.
* **Cải tiến & Khắc phục**:
  - Cập nhật hàm `submitOrder` trong `index.html`: Không âm thầm giả lập thành công nữa mà hiển thị thông báo cảnh báo rõ ràng khi `GAS_API_URL` chưa được thiết lập, tránh gây hiểu lầm cho người vận hành.
  - Hướng dẫn rõ ràng 5 bước lấy URL Web App Apps Script (`/exec`) và dán vào `config.js` để kích hoạt luồng gửi mail tự động tức thì.

---

### [v2.4.1] — 2026-11-08: Đồng bộ Nội dung Thông báo Tuần (`47 phần quà`) & Làm rõ Cơ chế Auto-Deploy GitHub Pages
* **Đồng bộ nội dung Thông báo tuần**: Đồng bộ số lượng quà tặng (`47 phần quà`) trong file `config.js` để đồng nhất với chỉnh sửa của chủ tiệm trên `index.html`.
* **Cơ chế cập nhật tự động (Zero-Deploy Overhead)**: Xác nhận GitHub Pages tự động build và xuất bản trong vòng 30s sau mỗi commit trên `main`, không cần bất kỳ thao tác deploy thủ công nào.

---

### [v2.4.0] — 2026-11-08: Sửa lỗi Đồng bộ Cột K (`Status`) trên `Orders_Master`, Bổ sung Live Google Sheets GViz JSONP & Đồng bộ 100% Dữ liệu Thực tế
* **Nguyên nhân gốc (Root Cause)**:
  - Khi mở Web App trên GitHub Pages (`https://xjithemx.github.io/heni_webapp/`) trong lúc `GAS_API_URL` trong `config.js` chưa được điền, hàm `searchOrder()` rơi vào nhánh dự phòng (`mockOrders`) vốn chỉ chứa 4 đơn mẫu cố định (trong đó đơn `#HN-592467` của khách `Vy` bị gán cứng ngày `04/11/2026` và trạng thái `Đã tiếp nhận` -> hiển thị `Chưa thanh toán`, đồng thời thiếu đơn `#HN-066384`).
  - Trong bảng `Orders_Master`, Cột J lưu trạng thái tiếp nhận mặc định (`Đã tiếp nhận`) còn **Cột K (`Status`)** mới là nơi chủ tiệm cập nhật trạng thái thanh toán (`Paid`, `Cancelled`).
* **Giải pháp đã triển khai (`index.html`, `config.js`, `code.gs`)**:
  1. **Tích hợp Live Google Sheets GViz JSONP (`fetchLiveOrdersFromSheet`) trong `index.html`**: Tự động truy vấn trực tiếp tab `Orders_Master` của Google Sheet (`1sjkxZS37_g-R3JowKI99AkaNTCb_HjhcAgrDAInrgb8`) theo thời gian thực ngay trên trình duyệt mà không bị chặn CORS khi chủ tiệm đã đăng nhập Google hoặc bật chia sẻ link.
  2. **Đồng bộ 100% toàn bộ 16 đơn hàng thực tế từ `Orders_Master` vào `config.js` (`FALLBACK_ORDERS`) & `index.html`**: Cập nhật đầy đủ cả 2 đơn của khách `Vy` (`#HN-592467` ngày `02/11/2026` - `30.000đ` - `Paid` và `#HN-066384` ngày `29/10/2026` - `25.000đ` - `Paid`) cùng toàn bộ 14 đơn hàng còn lại đúng 100% với Cột K trên Google Sheets.
  3. **Ưu tiên tuyệt đối Cột K (`Status`) & Hỗ trợ nhãn `Đã hủy` (`Cancelled`)**: Chuẩn hóa hàm `normalizeOrderStatus(colK, colJ)` trên cả `index.html` và `code.gs`, hiển thị đúng 3 trạng thái: **`Đã thanh toán`** (Xanh lá - `Paid`), **`Đã hủy`** (Xám - `Cancelled`), và **`Chưa thanh toán`** (Cam - trống/chưa trả).
  4. **Cập nhật `processOrder()` trong `code.gs`**: Ghi đủ 11 cột (`A..K`) khi tạo đơn mới và xử lý an toàn cột `Tổng Tiền` có dấu phẩy ngăn cách hàng nghìn.

---

### [v2.3.0] — 2026-11-08: Chuẩn hóa Hệ thống Tài liệu Dự án (`prd.md`, `usage_guide.md`, `README.md`, `AGENTS.md`) & Đồng bộ Workspace
* **Tài liệu hóa toàn diện**:
  - Tạo mới [`prd.md`](./prd.md): Ghi lại đầy đủ kiến trúc Hybrid (GitHub CDN + Google Sheets), cấu trúc 6 bảng dữ liệu (`Dim_Menu`, `Orders_Master`, `Fact_Order_Items`, `payment_method`, `Dim_Config`, `Tracking`) và đặc tả chi tiết mọi luồng tính năng.
  - Tạo mới [`usage_guide.md`](./usage_guide.md): Hướng dẫn vận hành thực tế từng bước cho chủ tiệm 1 người (quản lý menu, thông báo tuần, thanh toán, báo cáo nấu sữa 20h00 và cách copy `code.gs` sạch không dính lỗi cú pháp).
  - Tạo mới [`AGENTS.md`](./AGENTS.md): Thiết lập quy tắc bắt buộc cho mọi AI Agent/Developer khi làm việc trên dự án — luôn phải cập nhật đồng bộ `prd.md`, `usage_guide.md` và `README.md` sau mỗi lần nâng cấp hoặc sửa lỗi.
* **Khắc phục lỗi copy `code.gs` (`Unexpected identifier 'Antigravity'`)**:
  - Đồng bộ hóa file `code.gs` và `index.html` trên mọi đường dẫn workspace và hướng dẫn copy raw file để tránh copy nhầm tiêu đề giao diện.

---

### [v2.2.0] — 2026-11-08: Sửa dứt điểm Tính năng Tra Cứu Lịch Sử Đơn Hàng, Vá lỗi `getPaymentInfo` & Nâng cấp UX Thanh toán (`1edb17b`, `96d6aa0`)
* **Debug & Sửa lỗi Tra cứu Lịch sử Đơn hàng (`searchOrder` trong `index.html` & `searchOrders` trong `code.gs`)**:
  - *Nguyên nhân gốc*: Bản cũ dùng `.replace(/\D/g, '')` xóa sạch toàn bộ chữ cái nên khi nhập tên khách (VD: `"Lan Anh"`) chuỗi bị biến thành rỗng `""` và thoát hàm im lặng; đồng thời SĐT trên Google Sheets bị lưu dạng số mất số `0` đầu (`901234567` / `9.01234567E8`) khiến so sánh tuyệt đối bị trượt.
  - *Giải pháp đã triển khai*:
    1. Hỗ trợ **Tra cứu 3-trong-1**: Tìm theo **Tên khách hàng** (không phân biệt hoa/thường và không phân biệt dấu tiếng Việt — gõ `Lan Anh`, `lan anh`, `Anh` đều ra kết quả), tìm theo **Số điện thoại** (tự động xử lý scientific notation và số `0` đầu, hỗ trợ tìm 4–10 số cuối), hoặc tìm theo **Mã đơn** (`HN-751646`).
    2. Kiểm tra đồng thời cả Cột J và Cột K trên `Orders_Master` để nhận diện chính xác trạng thái `Paid` / `Đã thanh toán`.
    3. Bổ sung thông báo hướng dẫn rõ ràng khi bấm tra cứu lúc ô tìm kiếm đang trống và tích hợp dữ liệu mẫu dự phòng khi chạy Local/Preview.
* **Debug & Sửa lỗi `getPaymentInfo` trong `code.gs` (Dòng 232)**:
  - *Nguyên nhân gốc*: Trong tab `payment_method`, ô QR của dòng VCB (C3) đang để trống nên `cell.getValue()` trả về `null`, gọi `.toString()` gây lỗi `TypeError`.
  - *Giải pháp đã triển khai*: Kiểm tra `null`/`undefined` an toàn trước khi gọi `.toString()`, bọc `try/catch` từng dòng để luôn trả về thông tin thanh toán ổn định.
* **Nâng cấp Trải nghiệm Người dùng (UX Polish)**:
  - Đưa các hàm `removeAccents()` và `cleanPhone()` lên cấp toàn cục (Global Scope) trong `code.gs` và chuẩn hóa hiển thị SĐT có số `0` đầu trong email Báo cáo Nấu Sữa 20h00.
  - Thêm nút **`Copy` 1 chạm** bên cạnh Số MoMo, Số tài khoản VCB và Số tiền trong khung Hướng dẫn thanh toán.
  - Thêm kiểm tra độ dài Số điện thoại (9–11 số) khi đặt hàng và hỗ trợ phím `Escape` (`Esc`) để đóng nhanh Modal Giỏ hàng / Sidebar.

---

### [v2.1.0] — 2026-11-08: Chuyển dịch lên GitHub Pages CDN, Tối ưu Vận hành 1 Người & Tự động hóa Báo cáo Bếp 20h00 (`41e135a`)
* **Di chuyển toàn bộ 22 Hình ảnh từ Google Drive sang GitHub CDN (`images/`)**:
  - Tải và đồng bộ toàn bộ ảnh giao diện (`logo-only.jpg`, `base.jpg`, `logo.jpg`, `menu.jpg`, `post.jpg`, `program.jpg`), ảnh QR (`momo.jpg`) và 15 ảnh món ăn (`t2_s1.png` -> `t7_p1.png`) vào thư mục [`images/`](./images/).
  - Thời gian tải trang và hiển thị ảnh giảm từ 5–8 giây xuống **0.1 giây**, loại bỏ hoàn toàn lỗi quá tải băng thông của Google Drive.
* **Thiết lập File Cấu hình Nhanh [`config.js`](./config.js)**:
  - Cho phép chủ tiệm cập nhật nhanh danh sách email nhận báo cáo bếp (`KITCHEN_REPORT_EMAILS`), nội dung thông báo hàng tuần (`WEEKLY_BANNER`), link API (`GAS_API_URL`) và thực đơn hiển thị tức thì (`FALLBACK_MENU`) ngay trên giao diện web GitHub.
* **Tự động hóa Báo cáo Nấu Sữa 20h00 (`sendDailyKitchenReport` & `setupDaily20hTrigger` trong `code.gs`)**:
  - Tự động tổng hợp tổng số chai cần nấu theo từng món cho ngày giao kế tiếp kèm danh sách chi tiết khách hàng, SĐT, địa chỉ và ghi chú.
  - Gửi email tự động lúc 20h00 mỗi tối về email quản trị viên cấu hình trong `Dim_Config` / `config.js` (`bep.heni@example.com`).
* **Tự động điền cột `week` (`resolveCurrentWeekCode`)**:
  - Khi ghi đơn hàng mới vào `Fact_Order_Items`, tự động phát hiện và điền mã tuần hiện hành (`w1`, `w2`...) vào cột H.
* **Bảo vệ Quyền riêng tư Khách hàng**:
  - Loại bỏ cơ chế lưu thông tin khách hàng vào `localStorage` để khách hàng hoàn toàn yên tâm khi sử dụng.
* **Kích hoạt GitHub Pages**:
  - Cấu hình phát hành trực tiếp từ nhánh `main` tại địa chỉ `https://xjithemx.github.io/heni_webapp/`.

---

### [v2.0.0] — 2026-11-08: Tích hợp Bộ Kỹ năng Chuyên sâu (Agent Skills) (`0822af5`, `b7f3a2d`)
* Tích hợp 3 bộ kỹ năng chuẩn vào `.skills/` và `.claude/skills/`:
  1. `frontend-design` (Anthropic Official): Chuẩn hóa thẩm mỹ, typography và micro-copywriting.
  2. `taste-v3`: Kiểm soát chất lượng giao diện, chống slop UI và hoàn thiện chi tiết tương tác.
  3. `data-platform-alpha`: Đảm bảo tính toàn vẹn dữ liệu giữa Web App và Google Sheets.

---

### [v1.0.0] — 2026-11-08: Khởi tạo Repository (`e74e072`)
* Khởi tạo repository `xjithemx/heni_webapp` và tiếp nhận mã nguồn MVP ban đầu chạy trên Google Apps Script (`index.html`, `code.gs`) cùng cơ sở dữ liệu Google Sheets & Google Drive (`webapp_Heni`).
