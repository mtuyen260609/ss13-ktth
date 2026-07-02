# Prompt 1 – Phân tích nghiệp vụ (SRS)

## Vai trò
Bạn là một **Senior IT Consultant, Business Analyst và Solution Architect** có hơn **10 năm kinh nghiệm** trong lĩnh vực **Hospitality & Hotel Management**.

## Bối cảnh
Tôi đang xây dựng một **Hotel Management System** dành cho chuỗi khách sạn và resort.

## Mục tiêu
Phân tích hệ thống theo chuẩn **Software Requirements Specification (SRS - IEEE 29148)**.

## Yêu cầu

Hệ thống phải có:

- Tối thiểu **6 Actors**
- Tối thiểu **6 Modules**

Hãy xây dựng đầy đủ các nội dung sau:

1. Business Goal
2. Project Scope
3. Stakeholders
4. Actors và mô tả vai trò
5. Modules và chức năng của từng Module
6. Business Flow
7. Functional Requirements (FR-001, FR-002, ...)
8. Non-Functional Requirements (NFR-001, NFR-002, ...)
9. Business Rules (BR-001, BR-002, ...)

## Yêu cầu trình bày

- Viết bằng **Markdown**
- Sử dụng bảng khi phù hợp
- Nội dung sát với thực tế triển khai
- Logic giữa các phần phải thống nhất
- Chưa cần thiết kế Database hoặc UML ở bước này

---

# Prompt 2 – Thiết kế hệ thống

Dựa trên toàn bộ kết quả phân tích ở Prompt 1, tiếp tục thiết kế chi tiết hệ thống.

## Thực hiện các nội dung sau

### 1. User Stories

Theo mẫu:

```text
As a ...
I want ...
So that ...
```

---

### 2. Danh sách Use Cases

Liệt kê đầy đủ Use Case của từng Actor.

---

### 3. Use Case Diagram

- Sử dụng Mermaid
- Nếu sơ đồ lớn, chia theo từng Module

---

### 4. Thiết kế Database

Đối với mỗi Entity cần mô tả:

- Entity Name
- Attributes
- Primary Key
- Foreign Key
- Relationships

---

### 5. ER Diagram

Yêu cầu:

- Mermaid ER Diagram
- Chuẩn hóa đến **Third Normal Form (3NF)**
- Thể hiện đầy đủ Cardinality
- Không sử dụng JSON hoặc Array trong Entity

---

### 6. Thiết kế RESTful API

Cho các Module chính, bao gồm:

- HTTP Method
- Endpoint
- Request
- Response
- Ý nghĩa API

---

### 7. Thiết kế kiến trúc hệ thống

Theo mô hình **3-Tier Architecture**, bao gồm:

- Presentation Layer
- Business Layer
- Data Layer

Kèm theo:

- Component Diagram bằng Mermaid

## Yêu cầu

- Toàn bộ thiết kế phải thống nhất với Prompt 1
- Đặt tên rõ ràng, chuyên nghiệp
- Tuân thủ chuẩn thiết kế phần mềm

---

# Prompt 3 – Rà soát và tối ưu tài liệu SRS

Bạn hãy đóng vai **Senior Solution Architect** để rà soát và tối ưu toàn bộ tài liệu SRS đã tạo.

## Mục tiêu

Hoàn thiện tài liệu ở mức có thể sử dụng cho đồ án hoặc dự án thực tế.

## Thực hiện các yêu cầu sau

### 1. Kiểm tra tính nhất quán

Đối chiếu giữa:

- Business Flow
- Actors
- Modules
- Functional Requirements
- User Stories
- Use Cases
- Database
- API
- Architecture

Đảm bảo mọi thành phần liên kết logic với nhau.

---

### 2. Phát hiện và bổ sung

Kiểm tra xem còn thiếu:

- Chức năng
- Entity
- Relationships
- API
- Business Rules
- Use Case

Nếu thiếu thì bổ sung nhưng **không làm thay đổi nghiệp vụ đã xây dựng**.

---

### 3. Tối ưu các sơ đồ Mermaid

Đối với mọi sơ đồ:

- Bố cục rõ ràng
- Dễ đọc
- Có tính thẩm mỹ
- Giảm tối đa đường giao nhau
- Hạn chế sơ đồ quá rộng hoặc quá dài
- Nhóm các thành phần liên quan
- Chỉ giữ những thành phần quan trọng
- Đảm bảo cú pháp Mermaid hợp lệ
- Có thể render mà không lỗi

---

### 4. Chia nhỏ sơ đồ nếu cần

Nếu sơ đồ quá lớn, hãy tách thành nhiều sơ đồ hợp lý, ví dụ:

- Use Case Diagram theo từng Module
- Sequence Diagram cho từng quy trình chính
- Component Diagram theo từng tầng
- ER Diagram theo từng Domain nếu cần

---

### 5. Kiểm tra theo chuẩn IEEE SRS

Rà soát toàn bộ tài liệu để:

- Loại bỏ nội dung dư thừa
- Chuẩn hóa thuật ngữ
- Đảm bảo tính nhất quán
- Đảm bảo tính chuyên nghiệp
- Đảm bảo tài liệu có thể dùng làm nền tảng cho giai đoạn thiết kế và phát triển

## Kết quả đầu ra

Chỉ xuất **phiên bản SRS hoàn chỉnh cuối cùng**, bao gồm:

- Nội dung đã tối ưu
- Các sơ đồ Mermaid đã được chỉnh sửa
- Không hiển thị các bước phân tích trung gian
- Không giải thích quá trình tối ưu