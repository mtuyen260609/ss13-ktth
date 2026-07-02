# 🏨 Software Requirements Specification & System Design
## Hotel Management System (HMS) — Phiên bản Tối ưu Cuối cùng

---

| Thuộc tính | Chi tiết |
|---|---|
| **Tên tài liệu** | SRS + System Design Document (Consolidated) |
| **Phiên bản** | 2.0 (Reviewed & Optimized) |
| **Ngày rà soát** | 02/07/2026 |
| **Người rà soát** | Senior Solution Architect |
| **Chuẩn tham chiếu** | IEEE 830 / ISO/IEC 29148 / IEEE 1016 / USALI |
| **Trạng thái** | Final Draft — Ready for Stakeholder Review |

> **Nhật ký thay đổi v2.0:** Bổ sung entity `GuestFeedback` và `InventoryItem`; thêm US-017; thêm bảng truy vết FR↔US↔UC; tách Use Case Diagram thành 2 sơ đồ; tách ER Diagram thành 3 domain; thêm Sequence Diagram cho Check-in & Check-out; tối ưu toàn bộ Mermaid để render chính xác.

---

# PHẦN I — PHÂN TÍCH NGHIỆP VỤ (SRS)

---

## 1. Business Goal

Chuỗi khách sạn & resort xây dựng **nền tảng HMS tập trung**, thống nhất vận hành từ đặt phòng, nhận/trả phòng, F&B, đến thanh toán và CRM — trên toàn bộ các property trong chuỗi.

| ID | Mục tiêu chiến lược | KPI |
|---|---|---|
| BG-01 | Số hóa 100% quy trình vận hành | 0 nghiệp vụ thủ công bằng giấy tờ |
| BG-02 | Tối ưu công suất phòng | Occupancy ≥ 85%; RevPAR tăng ≥ 15% sau 12 tháng |
| BG-03 | Nâng cao trải nghiệm khách | GSS ≥ 4.5/5; NPS ≥ 60 |
| BG-04 | Quản lý tập trung toàn chuỗi | 1 dashboard duy nhất cho tất cả property |
| BG-05 | Giảm chi phí nhân sự thủ công | Giảm ≥ 20% trong 2 năm đầu |
| BG-06 | Tích hợp đa kênh phân phối | ≥ 5 kênh OTA/GDS/Direct trong quý đầu |
| BG-07 | Tuân thủ pháp lý tự động | Tự động khai báo lưu trú, xuất hóa đơn VAT |

---

## 2. Project Scope

### In-Scope

| Module | Mô tả |
|---|---|
| M01 — Reservation Management | Đặt phòng đa kênh, quản lý availability, rate plan |
| M02 — Front Desk Operations | Check-in, check-out, walk-in, folio management |
| M03 — Room & Housekeeping | Trạng thái phòng real-time, lịch dọn, sự cố bảo trì |
| M04 — F&B Management | POS, room service, KDS, tồn kho |
| M05 — Billing & Payment | Folio, thanh toán đa phương thức, hóa đơn VAT điện tử |
| M06 — CRM & Guest Profile | Hồ sơ khách, loyalty, feedback, VIP |
| M07 — Revenue Management | Dynamic pricing, channel sync, forecasting |
| M08 — Reporting & Analytics | Dashboard real-time, báo cáo vận hành, tuân thủ |

### Out-of-Scope

| Loại trừ | Lý do |
|---|---|
| Hệ thống ERP kế toán | Tích hợp qua API với ERP hiện có |
| CMMS quản lý tài sản cố định | Dự án riêng biệt |
| Guest Mobile App | Phase 2 |
| Hệ thống CCTV | Ngoài phạm vi phần mềm |
| Quản lý Spa/Gym chuyên sâu | Module addon Phase 2 |

---

## 3. Stakeholders

| STT | Stakeholder | Vai trò | Mức ảnh hưởng | Kỳ vọng chính |
|---|---|---|---|---|
| 1 | CEO / Owner | Ban lãnh đạo chuỗi | Rất cao | Doanh thu, chi phí, báo cáo tập trung |
| 2 | General Manager | Quản lý property | Rất cao | Vận hành hiệu quả, dashboard real-time |
| 3 | Revenue Manager | Phòng Revenue | Cao | Dynamic pricing, RevPAR, OTA sync |
| 4 | Front Office Manager | Bộ phận Lễ tân | Rất cao | Check-in/out nhanh, giao diện trực quan |
| 5 | Housekeeping Supervisor | Bộ phận HK | Cao | Lịch dọn rõ ràng, cập nhật tức thì |
| 6 | F&B Manager | Nhà hàng & Room Service | Cao | POS tích hợp, tồn kho, báo cáo |
| 7 | IT Manager | Bộ phận IT | Cao | Ổn định, bảo mật, dễ bảo trì |
| 8 | Finance / Kế toán | Phòng Kế toán | Cao | Báo cáo chính xác, xuất dữ liệu |
| 9 | Sales & Marketing | Phòng Kinh doanh | Trung bình | CRM, loyalty, phân tích khách |
| 10 | Khách hàng (Guest) | Người lưu trú | Cao | Trải nghiệm liền mạch, hóa đơn rõ ràng |
| 11 | Cơ quan Nhà nước | Công an, Thuế, Sở DL | Trung bình | Khai báo lưu trú, báo cáo thuế |
| 12 | OTA Partners | Booking.com, Agoda... | Trung bình | Kết nối API chuẩn, đồng bộ chính xác |

---

## 4. Actors

| STT | Actor | Loại | Trách nhiệm chính |
|---|---|---|---|
| 1 | **Guest (Khách hàng)** | Primary Human | Đặt phòng, check-in/out, dùng dịch vụ, thanh toán |
| 2 | **Receptionist (Lễ tân)** | Primary Human | Check-in/out, gán phòng, folio, hóa đơn, giải quyết yêu cầu |
| 3 | **Housekeeping Staff** | Primary Human | Cập nhật trạng thái phòng, báo cáo sự cố, dọn minibar |
| 4 | **F&B Staff** | Primary Human | Nhận order, chuyển bếp, post folio, quản lý bàn |
| 5 | **General Manager** | Secondary Human | Dashboard real-time, phê duyệt discount, báo cáo vận hành |
| 6 | **Revenue Manager** | Secondary Human | Dynamic pricing, rate plan, OTA strategy, pickup report |
| 7 | **System Administrator** | Secondary Human | Quản lý user/role, cấu hình hệ thống, giám sát, backup |
| 8 | **OTA / Channel Manager** | External System | Gửi booking, đồng bộ availability & rate hai chiều |
| 9 | **Payment Gateway** | External System | Xử lý giao dịch thẻ, QR, ví điện tử |
| 10 | **Cơ quan Nhà nước** | External System | Nhận khai báo lưu trú, báo cáo thuế VAT |

---

## 5. Functional Requirements

| ID | Tên chức năng | Module | Actor | Mô tả | Ưu tiên |
|---|---|---|---|---|---|
| FR-001 | Tạo đặt phòng trực tiếp | M01 | Receptionist | Tạo reservation với thông tin khách, loại phòng, ngày, rate plan | High |
| FR-002 | Nhận booking từ OTA/GDS | M01 | OTA System | Tự động nhận và tạo reservation qua Channel Manager API | High |
| FR-003 | Kiểm tra Availability | M01 | Receptionist / Revenue Mgr | Hiển thị grid phòng trống theo loại phòng và ngày | High |
| FR-004 | Quản lý Rate Plan | M01 | Revenue Manager | CRUD rate plan với điều kiện, kênh, ngày hiệu lực, chính sách hủy | High |
| FR-005 | Gửi email xác nhận đặt phòng | M01 | HMS Auto | Gửi email xác nhận tự động sau khi tạo reservation | High |
| FR-006 | Check-in | M02 | Receptionist | Xác minh CCCD, gán phòng, thu cọc, kích hoạt folio, cấp key card | High |
| FR-007 | Check-out & Thanh toán | M02 | Receptionist | Hiển thị folio, thanh toán đa phương thức, trả phòng, xuất hóa đơn | High |
| FR-008 | Folio Management | M02 | Receptionist / HMS | Quản lý charge thời gian thực: room charge, F&B, dịch vụ, tách/gộp folio | High |
| FR-009 | Room Status Management | M03 | Housekeeping / Receptionist | Cập nhật và hiển thị trạng thái phòng real-time (Vacant/Occupied/Dirty/Clean/Inspected/OOO) | High |
| FR-010 | Lịch dọn phòng tự động | M03 | HMS Auto | Phân công task dọn theo check-out, ưu tiên phòng cần gán cho khách mới | High |
| FR-011 | Báo cáo sự cố & Bảo trì | M03 | Housekeeping | Tạo và theo dõi maintenance ticket theo mức độ ưu tiên | Medium |
| FR-012 | POS — Order F&B | M04 | F&B Staff | Nhập order, gửi KDS, tích hợp post-to-room hoặc thanh toán tại bàn | High |
| FR-013 | Room Service Order | M04 | Receptionist / F&B | Nhận order room service, gửi bếp, cộng folio phòng | High |
| FR-014 | Minibar Management | M04 | Housekeeping | Ghi nhận tiêu thụ minibar, tự động post vào folio | Medium |
| FR-015 | Inventory F&B | M04 | F&B Manager | Quản lý tồn kho nguyên vật liệu, cảnh báo dưới ngưỡng tối thiểu | Medium |
| FR-016 | Guest Profile Management | M06 | Receptionist | Tạo và quản lý hồ sơ khách: thông tin, sở thích, lịch sử, VIP | High |
| FR-017 | Loyalty Program | M06 | HMS Auto | Tích điểm sau lưu trú Direct, đổi điểm khi thanh toán, quản lý tier | Medium |
| FR-018 | Guest Feedback & Survey | M06 | HMS Auto | Gửi khảo sát T+1 sau check-out, lưu kết quả vào profile | Medium |
| FR-019 | Dynamic Pricing | M07 | Revenue Manager | Cấu hình rule tự động điều chỉnh giá theo occupancy, mùa, sự kiện | High |
| FR-020 | Channel Manager Sync | M07 | HMS Auto | Đồng bộ availability và rate hai chiều với tất cả OTA trong ≤ 5 giây | High |
| FR-021 | Night Audit | M05 | HMS Auto | Đăng room charge, chốt ngày kế toán, tạo Daily Report tự động lúc 02:00 SA | High |
| FR-022 | Hóa đơn VAT điện tử | M05 | Receptionist | Xuất hóa đơn VAT điện tử tích hợp hệ thống thuế, gửi email khách | High |
| FR-023 | Khai báo lưu trú tự động | M02 | HMS Auto | Gửi thông tin khai báo đến cổng Cục Cảnh sát QLHC sau check-in | High |
| FR-024 | Multi-property Dashboard | M08 | GM / CEO | Dashboard tổng hợp real-time cho toàn chuỗi: occupancy, doanh thu, arrivals | High |
| FR-025 | Báo cáo doanh thu | M08 | GM / Revenue Mgr | Báo cáo theo kênh, loại phòng, thị trường, so sánh cùng kỳ | High |
| FR-026 | Quản lý phân quyền (RBAC) | Core | System Admin | Tạo user, gán role, giới hạn quyền theo module và property | High |
| FR-027 | No-show & Cancellation | M01 | Receptionist / HMS | Xử lý và tính phí tự động theo chính sách hủy của rate plan | High |
| FR-028 | Group Booking | M01 | Receptionist | Quản lý đặt phòng nhóm với rooming list, master bill | Medium |
| FR-029 | Discount Approval Workflow | M02 | GM | Workflow phê duyệt discount > 20% qua notification online | Medium |
| FR-030 | Custom Report Builder | M08 | GM | Tạo báo cáo tùy chỉnh, export PDF/Excel | Low |

---

## 6. Business Flow

| Bước | Actor | Hành động | Xử lý hệ thống | Kết quả |
|---|---|---|---|---|
| **B01** | Guest / OTA | Đặt phòng qua website, OTA, điện thoại | Kiểm tra availability, áp rate plan | Reservation tạo với PNR |
| **B02** | HMS Auto | — | Gửi email xác nhận đến khách | Email xác nhận |
| **B03** | Revenue Mgr | Theo dõi pickup, điều chỉnh giá | Dynamic pricing cập nhật, sync OTA | Rate cập nhật trên tất cả kênh |
| **B04** | HMS Auto | — | T-1: Gửi pre-arrival email/SMS | Khách nhận nhắc nhở + yêu cầu đặc biệt |
| **B05** | Receptionist | Chuẩn bị Arrivals List | Hiển thị danh sách khách đến hôm nay | Arrivals List sẵn sàng |
| **B06** | Guest | Đến quầy, xuất trình giấy tờ | Tra cứu reservation, xác minh CCCD/Hộ chiếu | Thông tin xác nhận |
| **B07** | Receptionist | Thực hiện Check-in | Gán phòng Inspected, kích hoạt folio, cấp key card, gửi khai báo lưu trú | Check-in hoàn tất |
| **B08** | Guest | Dùng dịch vụ F&B, Room Service | POS ghi nhận, KDS xử lý, post folio | Charge cộng dồn vào folio |
| **B09** | Housekeeping | Dọn phòng, cập nhật trạng thái | Room Status: Dirty→Cleaning→Clean→Inspected | Trạng thái phòng real-time |
| **B10** | HMS Auto | — | 02:00 SA: Night Audit tự động | Room charge đăng, ngày chốt, Daily Report tạo |
| **B11** | Guest | Yêu cầu Check-out | Hiển thị folio đầy đủ, kiểm tra balance | Folio trình bày cho khách |
| **B12** | Receptionist | Xử lý thanh toán | Payment Gateway giao dịch, xuất hóa đơn VAT | Thanh toán xong, hóa đơn gửi email |
| **B13** | HMS Auto | — | Room Status → Dirty, thông báo HK | Lịch dọn cập nhật |
| **B14** | HMS Auto | — | T+1: Gửi email khảo sát hài lòng | Survey gửi khách |
| **B15** | Guest | Điền khảo sát | Ghi nhận feedback, cập nhật GSS score | Profile cập nhật |
| **B16** | GM / Revenue Mgr | Xem báo cáo | Dashboard tổng hợp đa chiều | Báo cáo sẵn sàng |
| **B17** *(Exception)* | Receptionist | Xử lý No-show | Áp chính sách hủy, giải phóng phòng | Phí No-show ghi nhận |
| **B18** *(Exception)* | Guest | Hủy đặt phòng | Tính phí theo policy, hoàn tiền | Reservation Cancelled |

---

## 7. Non-Functional Requirements

| ID | Danh mục | Mô tả | Tiêu chí đo lường |
|---|---|---|---|
| NFR-001 | Security | Xác thực MFA bắt buộc cho toàn bộ staff | 100% tài khoản có MFA; khóa sau 5 lần sai |
| NFR-002 | Security | RBAC phân quyền theo module | Mỗi role chỉ truy cập module được cấp; không quyền mặc định vượt role |
| NFR-003 | Security | Mã hóa truyền tải & lưu trữ | TLS 1.3 cho API; AES-256 cho dữ liệu nhạy cảm |
| NFR-004 | Security | PCI-DSS cho thanh toán thẻ | Không lưu CVV/số thẻ đầy đủ; tokenization; PCI-DSS Level 1 |
| NFR-005 | Security | OWASP Top 10 | WAF bắt buộc; penetration test hàng quý |
| NFR-006 | Performance | Thời gian phản hồi màn hình chính | P95 ≤ 1.5 giây (Check-in, Room Status, Folio) |
| NFR-007 | Performance | Night Audit | Hoàn thành ≤ 10 phút/property |
| NFR-008 | Performance | Concurrent users | ≥ 200 user/property; ≥ 2.000 toàn chuỗi |
| NFR-009 | Performance | OTA sync latency | ≤ 5 giây sau thay đổi availability/rate |
| NFR-010 | Availability | Uptime | ≥ 99.9% (< 8.7 giờ downtime/năm) |
| NFR-011 | Availability | No SPOF | Multi-AZ; auto failover ≤ 30 giây |
| NFR-012 | Availability | Maintenance | 02:00–04:00 SA; thông báo trước ≥ 72 giờ |
| NFR-013 | Reliability | Retry cho third-party | Retry tối đa 3 lần với exponential backoff; circuit breaker |
| NFR-014 | Reliability | Error handling | 100% API trả error code chuẩn; không lộ stack trace |
| NFR-015 | Reliability | Data integrity | Giao dịch tài chính phải ACID; không mất dữ liệu khi gián đoạn |
| NFR-016 | Scalability | Auto-scaling | Scale out khi CPU > 70%; scale in khi idle |
| NFR-017 | Scalability | Multi-tenant | Thêm property mới không thay đổi kiến trúc |
| NFR-018 | Scalability | Storage growth | Hỗ trợ tăng trưởng 100% data/năm trong 5 năm |
| NFR-019 | Maintainability | Kiến trúc module hóa | Deploy và update từng module độc lập |
| NFR-020 | Maintainability | API documentation | 100% API có OpenAPI 3.0 spec |
| NFR-021 | Maintainability | Cấu hình qua UI | Không cần thay đổi code cho tham số vận hành |
| NFR-022 | Logging | Structured logging | JSON log; INFO/WARN/ERROR; retention 2 năm |
| NFR-023 | Logging | Masking dữ liệu nhạy cảm | Số thẻ, CCCD, mật khẩu phải mask trong log |
| NFR-024 | Audit Trail | Immutable audit log | actor/action/before-after/timestamp/IP; không xóa/sửa |
| NFR-025 | Audit Trail | Retention | Audit log lưu tối thiểu 5 năm |
| NFR-026 | Compliance | Khai báo lưu trú | Nghị định 144/2021/NĐ-CP |
| NFR-027 | Compliance | Hóa đơn VAT điện tử | Nghị định 123/2020/NĐ-CP; Thông tư 78/2021/TT-BTC |
| NFR-028 | Compliance | Bảo vệ dữ liệu cá nhân | Nghị định 13/2023/NĐ-CP; consent management |
| NFR-029 | Privacy | Dữ liệu nhận dạng khách | CCCD/hộ chiếu mã hóa; chỉ role có quyền truy cập |
| NFR-030 | Privacy | Dữ liệu thanh toán | Không lưu CVV; tokenize số thẻ; PCI-DSS |
| NFR-031 | Backup & Recovery | Backup định kỳ | Full backup 03:00 SA hàng ngày; Incremental mỗi 4 giờ; 2 vị trí địa lý |
| NFR-032 | Backup & Recovery | RTO/RPO | RTO ≤ 2 giờ; RPO ≤ 4 giờ |
| NFR-033 | Usability | Ease of use | Nhân viên mới check-in thành thạo sau ≤ 2 giờ đào tạo |
| NFR-034 | Usability | Đa ngôn ngữ | Tiếng Việt (mặc định) + Tiếng Anh; dễ thêm ngôn ngữ mới |

---

## 8. Business Rules

| ID | Quy tắc | Mô tả | Xử lý vi phạm |
|---|---|---|---|
| BR-001 | Kiểm tra Availability | Chỉ đặt phòng khi còn trống; overbooking phải trong ngưỡng cấu hình | Thông báo hết phòng; đề xuất thay thế |
| BR-002 | Giá sàn (Floor Rate) | Mọi giao dịch bán phòng phải ≥ Floor Rate theo loại phòng | Yêu cầu phê duyệt GM trước khi bán dưới sàn |
| BR-003 | Xác minh giấy tờ Check-in | 100% khách phải xuất trình CCCD/Hộ chiếu hợp lệ | Không thể hoàn tất check-in nếu thiếu |
| BR-004 | Khai báo lưu trú | Phải khai báo trong 24 giờ sau check-in | Hệ thống gửi ngay; cảnh báo nếu thất bại |
| BR-005 | Phòng phải Inspected | Chỉ gán phòng có trạng thái Inspected | Cảnh báo lễ tân; không tự gán Dirty/Cleaning |
| BR-006 | Night Audit trước 06:00 SA | Bắt buộc chạy mỗi đêm | Cảnh báo Night Auditor và GM nếu quá 05:00 SA |
| BR-007 | Thanh toán đủ mới check-out | Folio balance = 0 trước khi cho phép check-out | Yêu cầu thanh toán; City Ledger cần phê duyệt GM |
| BR-008 | Phí hủy/No-show tự động | Tính phí theo rate plan và thời điểm hủy | Hệ thống tự tính; nhân viên không được miễn phí khi không có phê duyệt |
| BR-009 | Discount > 20% phải phê duyệt | GM phê duyệt online trước khi áp dụng | Workflow pending cho đến khi approve |
| BR-010 | Không trùng phòng | Một phòng không thể có 2 reservation active trùng ngày | Block + báo lỗi xung đột |
| BR-011 | Loyalty chỉ cho Direct booking | Không tích điểm cho booking qua OTA | Tự kiểm tra source; không tích nếu source = OTA |
| BR-012 | Rate Plan phải có thời hạn | valid_from và valid_to bắt buộc; không dùng sau hết hạn | Tự vô hiệu hóa; cảnh báo 7 ngày trước |
| BR-013 | Không xóa giao dịch tài chính | Chỉ Void/Reverse; không xóa vật lý | Không có nút Delete; chỉ Void với audit trail |
| BR-014 | OTA Sync hai chiều | Mọi thay đổi availability/rate phải sync lên OTA | Retry tự động; cảnh báo nếu sync thất bại > 5 phút |
| BR-015 | Phòng OOO không được bán | Phòng OOO/OOS ẩn khỏi availability | Cảnh báo nếu cố gán thủ công |
| BR-016 | Hóa đơn VAT sau thanh toán | Chỉ xuất khi balance = 0 | Button xuất hóa đơn chỉ hiện khi balance = 0 |
| BR-017 | VIP Alert | Reservation của khách VIP hiển thị cảnh báo nổi bật | Popup/Banner VIP khi lễ tân mở reservation VIP |
| BR-018 | Backup Restore Testing | Backup phải kiểm tra khả năng restore định kỳ | Test restore hàng tháng; ghi vào báo cáo IT |

---

# PHẦN II — USER STORIES

| US ID | Actor | Tóm tắt |
|---|---|---|
| US-001 | Receptionist | Đặt phòng trực tiếp tại quầy |
| US-002 | Revenue Manager | Nhận booking tự động từ OTA |
| US-003 | Receptionist | Check-in nhanh cho khách có đặt phòng |
| US-004 | Receptionist | Check-out và xuất hóa đơn VAT |
| US-005 | Housekeeping | Cập nhật trạng thái phòng trên mobile |
| US-006 | F&B Staff | Nhận và xử lý order Room Service |
| US-007 | System Admin | Chạy Night Audit tự động |
| US-008 | General Manager | Xem Dashboard vận hành real-time |
| US-009 | Revenue Manager | Cấu hình Dynamic Pricing |
| US-010 | Receptionist | Tra cứu hồ sơ và sở thích khách |
| US-011 | Receptionist | Xử lý hủy phòng và hoàn tiền |
| US-012 | F&B Manager | Theo dõi cảnh báo tồn kho F&B |
| US-013 | General Manager | Xem báo cáo doanh thu đa chiều |
| US-014 | General Manager | Phê duyệt discount vượt ngưỡng |
| US-015 | HMS Auto | Gửi khảo sát và thu thập feedback |
| US-016 | System Admin | Quản lý phân quyền người dùng |
| **US-017** | **HMS Auto** | **Khai báo lưu trú tự động** *(bổ sung v2.0)* |

---

### Chi tiết User Stories quan trọng (trích)

#### US-003 — Check-in nhanh

**As a** Receptionist,
**I want to** tra cứu reservation và hoàn tất check-in trong ≤ 3 phút,
**So that** giảm thời gian chờ và nâng cao trải nghiệm khách.

**Acceptance Criteria:**
- **Given** khách cung cấp tên hoặc PNR và CCCD
- **When** lễ tân xác minh thành công
- **Then** hệ thống gán phòng Inspected, kích hoạt folio, cấp key card, gửi khai báo lưu trú tự động trong ≤ 10 giây
- **And Given** phòng yêu cầu chưa sẵn sàng
- **When** khách đến sớm hơn giờ check-in
- **Then** hiển thị phòng thay thế cùng loại đang sẵn sàng

#### US-017 — Khai báo lưu trú tự động *(mới)*

**As a** Hệ thống HMS,
**I want to** tự động gửi thông tin khai báo lưu trú ngay sau khi check-in hoàn tất,
**So that** khách sạn luôn tuân thủ Nghị định 144/2021/NĐ-CP mà không cần thao tác thủ công.

**Acceptance Criteria:**
- **Given** lễ tân hoàn tất check-in cho khách Mr. Nguyen
- **When** hệ thống xử lý xong thao tác check-in
- **Then** thông tin khai báo gửi đến cổng Cục Cảnh sát QLHC trong ≤ 30 giây; ghi nhận trạng thái gửi thành công vào audit log
- **And Given** gửi khai báo thất bại (lỗi kết nối)
- **When** hệ thống retry không thành công sau 3 lần
- **Then** gửi cảnh báo email và push notification đến Receptionist và GM để xử lý thủ công

---

## Bảng Truy vết FR ↔ US ↔ UC

| FR ID | Tên FR | US | UC |
|---|---|---|---|
| FR-001 | Tạo đặt phòng trực tiếp | US-001 | UC-01 |
| FR-002 | Nhận booking OTA | US-002 | UC-02 |
| FR-003 | Kiểm tra Availability | US-001, US-002 | UC-01, UC-02 |
| FR-004 | Quản lý Rate Plan | US-009 | UC-11 |
| FR-005 | Email xác nhận | US-001, US-002 | UC-01, UC-02 |
| FR-006 | Check-in | US-003 | UC-04 |
| FR-007 | Check-out | US-004 | UC-05 |
| FR-008 | Folio Management | US-004 | UC-05 |
| FR-009 | Room Status | US-005 | UC-07 |
| FR-010 | Lịch dọn phòng | US-005 | UC-07 |
| FR-011 | Báo cáo sự cố | US-005 | UC-08 |
| FR-012 | POS F&B | US-006 | UC-09 |
| FR-013 | Room Service | US-006 | UC-09 |
| FR-015 | Inventory F&B | US-012 | — |
| FR-016 | Guest Profile | US-010 | UC-13 |
| FR-017 | Loyalty Program | US-010 | UC-13 |
| FR-018 | Guest Feedback | US-015 | — |
| FR-019 | Dynamic Pricing | US-009 | UC-11 |
| FR-020 | Channel Sync | US-002 | UC-12 |
| FR-021 | Night Audit | US-007 | UC-10 |
| FR-022 | Hóa đơn VAT | US-004 | UC-05 |
| FR-023 | Khai báo lưu trú | **US-017** | UC-04 |
| FR-024 | Multi-property Dashboard | US-008, US-013 | UC-14 |
| FR-025 | Báo cáo doanh thu | US-013 | UC-14 |
| FR-026 | Phân quyền RBAC | US-016 | — |
| FR-027 | No-show & Cancellation | US-011 | UC-03 |
| FR-029 | Discount Approval | US-014 | — |

---

# PHẦN III — USE CASES

## Danh sách Use Cases

| UC ID | Tên | Actor chính | Module |
|---|---|---|---|
| UC-01 | Tạo đặt phòng mới | Receptionist / Guest | M01 Reservation |
| UC-02 | Nhận booking tự động từ OTA | Channel Manager | M01 Reservation |
| UC-03 | Hủy đặt phòng | Receptionist | M01 Reservation |
| UC-04 | Check-in | Receptionist | M02 Front Desk |
| UC-05 | Check-out & Thanh toán | Receptionist | M02 / M05 |
| UC-06 | Đổi phòng trong kỳ lưu trú | Receptionist | M02 Front Desk |
| UC-07 | Cập nhật trạng thái phòng | Housekeeping | M03 Housekeeping |
| UC-08 | Báo cáo sự cố bảo trì | Housekeeping | M03 Housekeeping |
| UC-09 | Nhận và xử lý order F&B | F&B Staff | M04 F&B |
| UC-10 | Night Audit | HMS Scheduler | M05 Billing |
| UC-11 | Cấu hình Dynamic Pricing | Revenue Manager | M07 Revenue |
| UC-12 | Đồng bộ OTA | HMS Auto | M07 Revenue |
| UC-13 | Quản lý Guest Profile | Receptionist | M06 CRM |
| UC-14 | Xem Dashboard & Báo cáo | General Manager | M08 Reporting |

---

## Sơ đồ Use Case

### Diagram 1 — Core Operations (Guest-facing)

```mermaid
graph LR
    Guest(["👤 Guest"])
    Recept(["👤 Receptionist"])
    HK(["👤 Housekeeping"])
    FB(["👤 F&B Staff"])
    OTA(["🌐 OTA/Channel Mgr"])
    PG(["🌐 Payment Gateway"])
    GOV(["🌐 Cơ quan NN"])

    subgraph RES["M01 — Reservation"]
        UC01["Tạo đặt phòng"]
        UC02["Nhận booking OTA"]
        UC03["Hủy đặt phòng"]
    end

    subgraph FD["M02 — Front Desk"]
        UC04["Check-in"]
        UC05["Check-out"]
        UC06["Đổi phòng"]
    end

    subgraph HKM["M03 — Housekeeping"]
        UC07["Cập nhật Room Status"]
        UC08["Báo cáo sự cố"]
    end

    subgraph FBM["M04 — F&B"]
        UC09["Xử lý order F&B"]
    end

    Guest --> UC01
    Guest --> UC03
    Recept --> UC01
    Recept --> UC03
    Recept --> UC04
    Recept --> UC05
    Recept --> UC06
    OTA --> UC02
    HK --> UC07
    HK --> UC08
    FB --> UC09
    UC05 --> PG
    UC04 --> GOV
```

### Diagram 2 — Management Operations (Staff-facing)

```mermaid
graph LR
    GM(["👤 General Manager"])
    RM(["👤 Revenue Manager"])
    SA(["👤 System Admin"])
    HMS(["⚙️ HMS Scheduler"])
    OTA2(["🌐 OTA System"])

    subgraph BIL["M05 — Billing"]
        UC10["Night Audit"]
    end

    subgraph REV["M07 — Revenue"]
        UC11["Dynamic Pricing"]
        UC12["OTA Sync"]
    end

    subgraph CRM["M06 — CRM"]
        UC13["Guest Profile Mgmt"]
    end

    subgraph RPT["M08 — Reporting"]
        UC14["Dashboard & Báo cáo"]
    end

    GM --> UC14
    GM --> UC10
    RM --> UC11
    RM --> UC14
    SA --> UC10
    HMS --> UC10
    HMS --> UC12
    UC12 --> OTA2
```

---

## Chi tiết Use Case quan trọng

### UC-04 — Check-in

| Thuộc tính | Nội dung |
|---|---|
| **Tiền điều kiện** | Reservation trạng thái Confirmed; có phòng Inspected; khách đến ngày hôm nay |
| **Luồng chính** | 1. Tra cứu PNR/tên → 2. Xác minh CCCD/Hộ chiếu → 3. Kiểm tra phòng Inspected → 4. Gán phòng → 5. Thu cọc/pre-auth → 6. Kích hoạt folio → 7. Cấp key card → 8. Gửi khai báo lưu trú → 9. In welcome letter |
| **Luồng ngoại lệ** | Không có reservation: tạo Walk-in mới; Phòng chưa sẵn: đề xuất upgrade hoặc chờ; Early check-in: tính phí theo policy |
| **Hậu điều kiện** | Reservation = In-house; Folio kích hoạt; Khai báo lưu trú gửi thành công |

### UC-05 — Check-out & Thanh toán

| Thuộc tính | Nội dung |
|---|---|
| **Tiền điều kiện** | Reservation trạng thái In-house; ngày check-out đúng hoặc đã phê duyệt late |
| **Luồng chính** | 1. Mở folio → 2. Hiển thị toàn bộ charges → 3. Khách xác nhận → 4. Chọn phương thức thanh toán → 5. Payment Gateway xử lý → 6. Xuất hóa đơn VAT → 7. Gửi email → 8. Room Status → Dirty → 9. Thông báo HK |
| **Luồng ngoại lệ** | Balance âm: hoàn tiền; Gateway lỗi: thử phương thức khác; Tranh chấp charge: ghi note, chuyển GM |
| **Hậu điều kiện** | Reservation = Checked-out; Folio đóng; Room Status = Dirty; Loyalty points cộng |

---

# PHẦN IV — THIẾT KẾ CƠ SỞ DỮ LIỆU

## Danh sách Entities (bổ sung v2.0)

| STT | Entity | Mô tả | Module |
|---|---|---|---|
| 1 | Property | Thông tin từng property trong chuỗi | Core |
| 2 | RoomType | Loại phòng (Standard, Deluxe, Suite…) | Room Mgmt |
| 3 | Room | Phòng cụ thể | Room Mgmt |
| 4 | Guest | Hồ sơ khách hàng | CRM |
| 5 | Reservation | Đặt phòng | Reservation |
| 6 | ReservationRoom | Chi tiết phòng trong reservation | Reservation |
| 7 | Folio | Hóa đơn tổng hợp lưu trú | Billing |
| 8 | FolioCharge | Dòng charge trong folio | Billing |
| 9 | Payment | Giao dịch thanh toán | Billing |
| 10 | RatePlan | Gói giá | Revenue |
| 11 | HousekeepingTask | Nhiệm vụ dọn phòng | Housekeeping |
| 12 | MaintenanceTicket | Ticket sự cố bảo trì | Housekeeping |
| 13 | FnBOrder | Order ăn uống | F&B |
| 14 | FnBOrderItem | Chi tiết từng món | F&B |
| 15 | MenuItem | Thực đơn | F&B |
| 16 | **InventoryItem** | Tồn kho nguyên vật liệu F&B *(mới v2.0)* | F&B |
| 17 | LoyaltyAccount | Tài khoản tích điểm | CRM |
| 18 | LoyaltyTransaction | Lịch sử điểm | CRM |
| 19 | **GuestFeedback** | Phản hồi sau lưu trú *(mới v2.0)* | CRM |
| 20 | User | Tài khoản nhân viên | Security |
| 21 | Role | Vai trò phân quyền | Security |
| 22 | AuditLog | Nhật ký thao tác | Security |

---

## ER Diagram — Domain 1: Property & Room

```mermaid
erDiagram
    Property {
        uuid property_id PK
        string name
        string city
        string country
        int star_rating
        string timezone
        time check_in_time
        time check_out_time
    }

    RoomType {
        uuid room_type_id PK
        uuid property_id FK
        string name
        int max_occupancy
        decimal base_rate
        decimal floor_rate
        jsonb amenities
    }

    Room {
        uuid room_id PK
        uuid property_id FK
        uuid room_type_id FK
        string room_number
        int floor
        enum status
        bool is_smoking
    }

    RatePlan {
        uuid rate_plan_id PK
        uuid property_id FK
        string name
        enum rate_type
        date valid_from
        date valid_to
        bool is_active
        jsonb cancellation_policy
    }

    Property ||--o{ RoomType : "has"
    Property ||--o{ Room : "contains"
    Property ||--o{ RatePlan : "defines"
    RoomType ||--o{ Room : "categorizes"
```

## ER Diagram — Domain 2: Reservation, Billing & Payment

```mermaid
erDiagram
    Guest {
        uuid guest_id PK
        string first_name
        string last_name
        string email
        string phone
        string nationality
        enum id_type
        string id_number
        date id_expiry
        date date_of_birth
        enum vip_level
        jsonb preferences
        bool is_blacklisted
    }

    Reservation {
        uuid reservation_id PK
        uuid property_id FK
        uuid guest_id FK
        uuid rate_plan_id FK
        string pnr
        enum source
        enum status
        date check_in_date
        date check_out_date
        int adults
        int children
        string ota_ref
    }

    ReservationRoom {
        uuid res_room_id PK
        uuid reservation_id FK
        uuid room_type_id FK
        uuid room_id FK
        decimal rate_per_night
        int total_nights
    }

    Folio {
        uuid folio_id PK
        uuid reservation_id FK
        uuid guest_id FK
        enum folio_type
        decimal balance
        enum status
        timestamp opened_at
        timestamp closed_at
    }

    FolioCharge {
        uuid charge_id PK
        uuid folio_id FK
        enum charge_type
        string description
        decimal amount
        decimal tax_amount
        uuid reference_id
        timestamp posted_at
        bool is_voided
    }

    Payment {
        uuid payment_id PK
        uuid folio_id FK
        decimal amount
        string currency
        enum method
        string gateway_ref
        enum status
        timestamp paid_at
    }

    Guest ||--o{ Reservation : "makes"
    Guest ||--o{ Folio : "billed_to"
    Reservation ||--o{ ReservationRoom : "includes"
    Reservation ||--o{ Folio : "generates"
    Folio ||--o{ FolioCharge : "contains"
    Folio ||--o{ Payment : "settled_by"
```

## ER Diagram — Domain 3: Housekeeping, F&B & CRM

```mermaid
erDiagram
    HousekeepingTask {
        uuid task_id PK
        uuid room_id FK
        uuid assigned_to FK
        enum task_type
        date scheduled_date
        enum status
        timestamp completed_at
    }

    MaintenanceTicket {
        uuid ticket_id PK
        uuid room_id FK
        uuid reported_by FK
        enum category
        string description
        enum priority
        enum status
        timestamp created_at
    }

    FnBOrder {
        uuid order_id PK
        uuid property_id FK
        uuid room_id FK
        uuid folio_id FK
        enum order_type
        string table_number
        enum status
        decimal total_amount
        timestamp ordered_at
    }

    FnBOrderItem {
        uuid item_id PK
        uuid order_id FK
        uuid menu_item_id FK
        int quantity
        decimal unit_price
    }

    MenuItem {
        uuid menu_item_id PK
        uuid property_id FK
        string category
        string name
        decimal price
        bool is_available
    }

    InventoryItem {
        uuid inventory_id PK
        uuid property_id FK
        string name
        string unit
        decimal quantity_in_stock
        decimal min_threshold
        decimal unit_cost
        timestamp last_updated
    }

    LoyaltyAccount {
        uuid loyalty_id PK
        uuid guest_id FK
        enum tier
        int points_balance
        int total_nights
        timestamp joined_at
    }

    LoyaltyTransaction {
        uuid txn_id PK
        uuid loyalty_id FK
        uuid reservation_id FK
        enum type
        int points
        timestamp created_at
    }

    GuestFeedback {
        uuid feedback_id PK
        uuid guest_id FK
        uuid reservation_id FK
        int overall_rating
        int cleanliness_rating
        int service_rating
        int fb_rating
        text comment
        timestamp submitted_at
    }

    FnBOrder ||--o{ FnBOrderItem : "has"
    MenuItem ||--o{ FnBOrderItem : "ordered_as"
    LoyaltyAccount ||--o{ LoyaltyTransaction : "records"
```

---

# PHẦN V — SEQUENCE DIAGRAMS

### Sequence: Check-in Flow

```mermaid
sequenceDiagram
    actor Guest
    participant Recept as Receptionist
    participant HMS as HMS System
    participant PG as Payment Gateway
    participant GOV as Gov Portal

    Guest->>Recept: Xuất trình CCCD + PNR
    Recept->>HMS: Tra cứu reservation (PNR / tên)
    HMS-->>Recept: Thông tin reservation + guest profile
    Recept->>HMS: Xác minh CCCD, chọn phòng
    HMS->>HMS: Kiểm tra phòng = Inspected
    HMS-->>Recept: Phòng 305 sẵn sàng

    alt Thu cọc bằng thẻ
        Recept->>PG: Pre-authorization thẻ
        PG-->>Recept: Authorization success
    end

    Recept->>HMS: Confirm check-in (room 305)
    HMS->>HMS: Tạo Folio, cập nhật Room Status = Occupied
    HMS->>GOV: Gửi khai báo lưu trú (async)
    GOV-->>HMS: Xác nhận khai báo
    HMS-->>Recept: Key card code + Welcome letter
    Recept->>Guest: Cấp key card, thông báo phòng 305
```

### Sequence: Check-out & Payment Flow

```mermaid
sequenceDiagram
    actor Guest
    participant Recept as Receptionist
    participant HMS as HMS System
    participant PG as Payment Gateway
    participant EINV as E-Invoice System

    Guest->>Recept: Yêu cầu check-out
    Recept->>HMS: Mở folio theo reservation
    HMS-->>Recept: Folio đầy đủ (Room + F&B + Service charges)
    Recept->>Guest: Trình bày folio để xem xét

    alt Khách đồng ý
        Guest->>Recept: Xác nhận và chọn phương thức
        Recept->>PG: Xử lý thanh toán
        PG-->>Recept: Payment success (Ref #VNP123)

        Recept->>HMS: Ghi nhận payment, đóng folio
        HMS->>EINV: Yêu cầu xuất hóa đơn VAT
        EINV-->>HMS: Invoice URL
        HMS-->>Recept: Folio closed, Invoice ready
        HMS->>Guest: Email hóa đơn VAT + cảm ơn
        HMS->>HMS: Room Status = Dirty, tạo HK Task

    else Khách tranh chấp charge
        Guest->>Recept: Phản đối một dòng charge
        Recept->>HMS: Void charge (với lý do)
        HMS-->>Recept: Charge voided, balance cập nhật
    end
```

---

# PHẦN VI — THIẾT KẾ RESTFUL API

> Chuẩn: RESTful, JSON body, Bearer JWT, prefix `/api/v1`.

### 6.1 Reservation API

| Method | Endpoint | Mô tả | Ưu tiên |
|---|---|---|---|
| `GET` | `/api/v1/availability?property_id&check_in&check_out&adults` | Kiểm tra phòng trống | High |
| `GET` | `/api/v1/reservations?property_id&date_from&date_to&status` | Danh sách reservation | High |
| `POST` | `/api/v1/reservations` | Tạo reservation mới | High |
| `GET` | `/api/v1/reservations/{id}` | Chi tiết reservation | High |
| `PATCH` | `/api/v1/reservations/{id}` | Cập nhật reservation | High |
| `POST` | `/api/v1/reservations/{id}/cancel` | Hủy reservation | High |
| `POST` | `/api/v1/reservations/{id}/checkin` | Thực hiện check-in | High |
| `POST` | `/api/v1/reservations/{id}/checkout` | Thực hiện check-out | High |

### 6.2 Room & Housekeeping API

| Method | Endpoint | Mô tả | Ưu tiên |
|---|---|---|---|
| `GET` | `/api/v1/rooms?property_id&status&floor` | Danh sách phòng | High |
| `PATCH` | `/api/v1/rooms/{id}/status` | Cập nhật trạng thái phòng | High |
| `GET` | `/api/v1/housekeeping/tasks?date&assigned_to` | Danh sách task dọn phòng | High |
| `PATCH` | `/api/v1/housekeeping/tasks/{id}` | Cập nhật task | High |
| `POST` | `/api/v1/maintenance/tickets` | Tạo ticket sự cố | Medium |
| `PATCH` | `/api/v1/maintenance/tickets/{id}` | Cập nhật ticket | Medium |

### 6.3 Folio & Billing API

| Method | Endpoint | Mô tả | Ưu tiên |
|---|---|---|---|
| `GET` | `/api/v1/folios/{id}` | Chi tiết folio | High |
| `POST` | `/api/v1/folios/{id}/charges` | Thêm charge | High |
| `DELETE` | `/api/v1/folios/{id}/charges/{charge_id}` | Void charge (soft) | High |
| `POST` | `/api/v1/folios/{id}/payments` | Ghi nhận thanh toán | High |
| `POST` | `/api/v1/folios/{id}/split` | Tách folio | Medium |
| `POST` | `/api/v1/night-audit` | Chạy Night Audit | High |
| `POST` | `/api/v1/invoices` | Xuất hóa đơn VAT | High |

### 6.4 F&B API

| Method | Endpoint | Mô tả | Ưu tiên |
|---|---|---|---|
| `GET` | `/api/v1/fnb/menu?property_id&category` | Lấy thực đơn | High |
| `POST` | `/api/v1/fnb/orders` | Tạo order mới | High |
| `PATCH` | `/api/v1/fnb/orders/{id}/status` | Cập nhật trạng thái order | High |
| `POST` | `/api/v1/fnb/orders/{id}/post-to-room` | Post F&B vào folio | High |
| `GET` | `/api/v1/inventory?property_id` | Danh sách tồn kho | Medium |
| `PATCH` | `/api/v1/inventory/{id}` | Cập nhật tồn kho | Medium |

### 6.5 CRM & Guest API

| Method | Endpoint | Mô tả | Ưu tiên |
|---|---|---|---|
| `POST` | `/api/v1/guests` | Tạo guest profile | High |
| `GET` | `/api/v1/guests?name&email&id_number` | Tìm kiếm guest | High |
| `GET` | `/api/v1/guests/{id}` | Chi tiết profile | High |
| `PATCH` | `/api/v1/guests/{id}` | Cập nhật profile | High |
| `GET` | `/api/v1/guests/{id}/loyalty` | Tài khoản loyalty | Medium |
| `POST` | `/api/v1/guests/{id}/feedback` | Ghi nhận feedback | Medium |

### 6.6 Revenue & Reporting API

| Method | Endpoint | Mô tả | Ưu tiên |
|---|---|---|---|
| `GET` | `/api/v1/rate-plans?property_id&is_active` | Danh sách rate plan | High |
| `POST` | `/api/v1/rate-plans` | Tạo rate plan | High |
| `PATCH` | `/api/v1/rate-plans/{id}` | Cập nhật rate plan | High |
| `GET` | `/api/v1/reports/dashboard?property_id&date` | Dashboard real-time | High |
| `GET` | `/api/v1/reports/revenue?property_id&date_from&date_to` | Báo cáo doanh thu | High |
| `GET` | `/api/v1/reports/pickup?property_id&arrival_from` | Pickup report | Medium |
| `POST` | `/api/v1/reports/export` | Xuất PDF/Excel | Medium |

### 6.7 Auth API

| Method | Endpoint | Mô tả |
|---|---|---|
| `POST` | `/api/v1/auth/login` | Đăng nhập |
| `POST` | `/api/v1/auth/refresh` | Làm mới token |
| `POST` | `/api/v1/auth/logout` | Đăng xuất |
| `POST` | `/api/v1/auth/mfa/verify` | Xác thực MFA |

---

# PHẦN VII — KIẾN TRÚC HỆ THỐNG 3-TIER

## 7.1 Tổng quan 3-Tier

| Tier | Layer | Thành phần |
|---|---|---|
| Tier 1 | Presentation | React Web App, React Native App, Booking Engine, Channel Manager |
| Tier 2 | Application | API Gateway, 8 Microservices, Message Queue, Notification, Scheduler |
| Tier 3 | Data | PostgreSQL Primary/Replica, Redis, S3, Elasticsearch, Data Warehouse |

---

## 7.2 Component Diagram — Tổng thể

```mermaid
graph TB
    subgraph T1["Tier 1 — Presentation"]
        WEB["React Web App\nFront Desk / Manager"]
        MOB["React Native\nHousekeeping / F&B"]
        BKG["Booking Engine\nWebsite"]
    end

    subgraph SEC["Security Layer"]
        WAF["WAF"]
        LB["Load Balancer\nTLS 1.3"]
        GW["API Gateway\nJWT / Rate Limit"]
    end

    subgraph T2["Tier 2 — Application Services"]
        SVC1["Reservation\nService"]
        SVC2["Front Desk\nService"]
        SVC3["Housekeeping\nService"]
        SVC4["F&B Service"]
        SVC5["Billing Service\nJava/Spring Boot"]
        SVC6["CRM Service"]
        SVC7["Revenue Service\nPython"]
        SVC8["Reporting Service\nPython"]
        MQ["Message Queue\nRabbitMQ"]
        NOTIFY["Notification\nSMS / Email / Push"]
        SCHED["Scheduler\nNight Audit / Survey"]
    end

    subgraph T3["Tier 3 — Data"]
        PG_W["PostgreSQL Primary\nWrite"]
        PG_R["PostgreSQL Replica\nRead"]
        REDIS["Redis\nCache / Session"]
        S3["Object Storage S3\nInvoices / Reports"]
        ES["Elasticsearch\nSearch"]
        DW["Data Warehouse\nAnalytics"]
    end

    subgraph EXT["External Systems"]
        OTA["OTA APIs"]
        PAYGATE["Payment Gateway"]
        EINV["E-Invoice"]
        GOV["Gov Portal"]
    end

    WEB --> WAF
    MOB --> WAF
    BKG --> WAF
    WAF --> LB --> GW

    GW --> SVC1
    GW --> SVC2
    GW --> SVC3
    GW --> SVC4
    GW --> SVC5
    GW --> SVC6
    GW --> SVC7
    GW --> SVC8

    SVC1 & SVC2 & SVC5 --> MQ
    MQ --> NOTIFY
    MQ --> SCHED

    SVC1 & SVC2 & SVC3 & SVC4 & SVC5 & SVC6 & SVC7 --> PG_W
    SVC8 --> PG_R
    PG_W --> PG_R

    GW & SVC1 & SVC2 --> REDIS
    SVC5 & SCHED --> S3
    SVC6 --> ES
    SVC8 --> DW

    SVC7 --> OTA
    SVC5 --> PAYGATE
    SVC5 --> EINV
    SVC2 --> GOV
```

---

## 7.3 Security Flow

```mermaid
flowchart LR
    A["Client"] --> B["WAF\nOWASP Rules"]
    B --> C["Load Balancer\nTLS 1.3"]
    C --> D["API Gateway\nJWT Validate\nRate Limit"]
    D --> E["Microservice\nBusiness Logic"]
    E --> F["DB\nAES-256"]
    G["Identity Provider\nKeycloak"] -- Issue JWT --> D
    E --> H["Audit Logger"]
    H --> I["Elasticsearch\n+ S3 Archive"]
```

---

## 7.4 High Availability Deployment

```mermaid
graph TB
    GLB["Global Load Balancer"]

    subgraph AZ1["Availability Zone 1"]
        APP1["App Cluster 1\nMicroservices"]
        DB1["PostgreSQL Primary"]
    end

    subgraph AZ2["Availability Zone 2"]
        APP2["App Cluster 2\nMicroservices"]
        DB2["PostgreSQL Replica"]
    end

    subgraph SHARED["Shared Infrastructure"]
        REDIS_C["Redis Cluster\nMulti-AZ"]
        MQ_C["Message Queue\nClustered"]
        S3_C["S3\nCross-region"]
    end

    GLB --> APP1
    GLB --> APP2
    APP1 --> DB1
    APP2 --> DB2
    DB1 -- Replication --> DB2
    APP1 & APP2 --> REDIS_C
    APP1 & APP2 --> MQ_C
    APP1 & APP2 --> S3_C
```

---

## 7.5 Technology Stack

| Layer | Component | Technology | Lý do chọn |
|---|---|---|---|
| Presentation | Web App | React 18 + TypeScript | Component-based, hiệu năng cao |
| Presentation | Mobile App | React Native + Expo | Chia sẻ code iOS/Android |
| Presentation | Booking Engine | Next.js (SSR) | SEO, tốc độ load tốt |
| Application | API Gateway | Kong / AWS API GW | Rate limiting, JWT, routing |
| Application | Reservation/FD/HK/F&B/CRM | Node.js / NestJS | Non-blocking I/O, TypeScript |
| Application | Billing | Java / Spring Boot | ACID transactions, độ tin cậy tài chính |
| Application | Revenue / Reporting | Python / FastAPI | ML libs cho pricing, analytics |
| Application | Message Queue | RabbitMQ / AWS SQS | Event-driven, reliable delivery |
| Data | Primary DB | PostgreSQL 16 (RDS Multi-AZ) | ACID, mature, JSON support |
| Data | Cache | Redis 7 (ElastiCache) | Sub-ms latency cho availability |
| Data | Search | Elasticsearch 8 | Full-text guest search |
| Data | Files | AWS S3 | Hóa đơn PDF, báo cáo |
| Data | Analytics | AWS Redshift | Long-term BI reporting |

---

# PHẦN VIII — TỔNG KẾT & KIỂM TRA NHẤT QUÁN

## Ma trận kiểm tra nhất quán

| Hạng mục | Số lượng | Phủ Actor | Phủ Module | Có DB Entity |
|---|---|---|---|---|
| Business Goals | 7 | ✅ | ✅ | — |
| Actors | 10 | — | ✅ | ✅ |
| Modules | 8 | ✅ | — | ✅ |
| Functional Requirements | 30 | ✅ | ✅ | ✅ |
| Non-Functional Requirements | 34 | — | ✅ | — |
| Business Rules | 18 | ✅ | ✅ | ✅ |
| User Stories | 17 | ✅ | ✅ | — |
| Use Cases | 14 | ✅ | ✅ | — |
| DB Entities | 22 | — | ✅ | — |
| API Endpoints | 44 | — | ✅ | ✅ |
| Mermaid Diagrams | 9 | ✅ | ✅ | ✅ |

## Các cải tiến trong v2.0

| Vấn đề phát hiện | Biện pháp xử lý |
|---|---|
| FR-023 (Khai báo lưu trú) không có US | Thêm **US-017** |
| FR-029 (Inventory) không có entity DB | Thêm **InventoryItem** entity |
| FR-018 (Feedback) không có entity DB | Thêm **GuestFeedback** entity |
| Use Case Diagram quá phức tạp (nested) | Tách thành **2 diagram** riêng biệt |
| ER Diagram 20+ entity trong 1 diagram | Tách thành **3 domain diagram** |
| Component Diagram có 30+ arrows chéo | Tái cấu trúc thành layout TB rõ ràng |
| Thiếu Sequence Diagram cho quy trình chính | Thêm **2 Sequence Diagram** (Check-in, Check-out) |
| Thiếu bảng truy vết FR↔US↔UC | Thêm **Traceability Matrix** |
| Thiếu lý do chọn technology | Thêm **Technology Rationale** table |

---

> *HMS SRS & System Design Document — Phiên bản 2.0 (Final Draft)*
> *Rà soát bởi: Senior Solution Architect — Ngày: 02/07/2026*
> *Tham chiếu: IEEE 830 | ISO/IEC 29148 | IEEE 1016 | USALI | PCI-DSS | Nghị định 144/2021 | Nghị định 123/2020 | Nghị định 13/2023*
