# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng (NFR)

## 1. Prompt thiết kế cho Antigravity

```text
# ROLE
Đóng vai trò Senior Solution Architect và System Analyst có kinh nghiệm thiết kế kiến trúc hệ thống Web API quy mô lớn 
sử dụng Spring Boot, MySQL, JWT và RESTful API.

# OBJECTIVE
Hãy xây dựng phần Non-Functional Requirements (NFR) cho hệ thống Guai-api nhằm đáp ứng yêu cầu 
về hiệu năng, khả năng mở rộng và bảo mật khi hệ thống phục vụ lượng truy cập lớn.

# CONTEXT
Hệ thống: Guai-api
Kiến trúc:
- Backend: Spring Boot
- Database: MySQL
- Authentication: JWT
- Authorization: RBAC
- RESTful API

Hệ thống phục vụ:
- Tra cứu sản phẩm
- Giỏ hàng
- Đặt hàng
- Thanh toán
- Quản lý người dùng

Khách hàng yêu cầu hệ thống có thể vận hành ổn định trong các đợt khuyến mãi với lưu lượng truy cập rất lớn.

# REQUIREMENTS

Hãy đặc tả đầy đủ các Non-Functional Requirements và bắt buộc phân tích chi tiết các nội dung sau:

1. Response Time
- Đề xuất thời gian phản hồi tối đa cho các API tra cứu sản phẩm.
- Xác định chỉ tiêu Response Time ở điều kiện tải bình thường và tải cao.
- Nêu tiêu chí đánh giá hiệu năng.

2. Database Performance
- Phân tích các nguy cơ gây chậm MySQL.
- Đề xuất chiến lược Indexing.
- Chỉ rõ các cột nên tạo Index.
- Đề xuất Composite Index nếu phù hợp.
- Đưa ra khuyến nghị tối ưu Query.

3. JWT Authentication
- Đặc tả thời gian xác thực JWT.
- Đề xuất thời gian sống (TTL) cho Access Token và Refresh Token.
- Phân tích độ trễ khi xác thực Token.
- Đề xuất các biện pháp tăng cường bảo mật.

# CONSTRAINTS
- Viết theo chuẩn Software Requirements Specification (SRS).
- Không viết code.
- Mỗi NFR phải có:
  - NFR ID
  - Category
  - Requirement
  - Technical Target
  - Measurement
- Các chỉ tiêu phải là số liệu định lượng rõ ràng.
- Trình bày dưới dạng bảng Markdown.

# OUTPUT FORMAT
Xuất kết quả dưới dạng Markdown Table.
```

# 2. Bảng Non-Functional Requirements (NFR)

| NFR ID | Category | Requirement | Technical Target | Measurement |
|--------|----------|-------------|------------------|-------------|
| NFR-01 | Response Time | API tra cứu sản phẩm phải phản hồi nhanh trong điều kiện tải bình thường. | Thời gian phản hồi ≤ **500 ms** cho 95% yêu cầu. | Đo bằng Response Time (P95). |
| NFR-02 | Response Time | API tra cứu sản phẩm khi tải cao vẫn phải đảm bảo hiệu năng. | Thời gian phản hồi ≤ **1000 ms** cho 95% yêu cầu khi hệ thống chịu tải lớn. | Đo bằng Response Time (P95) trong bài kiểm thử tải. |
| NFR-03 | Database Performance | Tối ưu truy vấn MySQL bằng Indexing trên các trường tìm kiếm thường xuyên. | Tạo Index cho các cột: `product_id`, `category_id`, `brand_id`, `status`, `price`. | Kiểm tra kế hoạch thực thi (EXPLAIN) và thời gian truy vấn. |
| NFR-04 | Database Performance | Sử dụng Composite Index cho các truy vấn kết hợp nhiều điều kiện. | Đề xuất Composite Index như `(category_id, status)` hoặc `(brand_id, status)` để giảm Full Table Scan. | Theo dõi số lượng truy vấn sử dụng Index và giảm thời gian thực thi. |
| NFR-05 | Database Performance | Tối ưu câu lệnh SQL để giảm tải cơ sở dữ liệu. | Hạn chế `SELECT *`, tối ưu JOIN, sử dụng phân trang (Pagination) và tránh truy vấn lặp (N+1 Query). | Đánh giá bằng thời gian truy vấn và mức sử dụng CPU của MySQL. |
| NFR-06 | JWT Security | Thời gian xác thực JWT phải đủ nhanh để không ảnh hưởng trải nghiệm người dùng. | Thời gian xác thực Token ≤ **100 ms** mỗi yêu cầu. | Đo thời gian xử lý Authentication Filter. |
| NFR-07 | JWT Security | Quy định thời gian sống của Token nhằm cân bằng giữa bảo mật và trải nghiệm người dùng. | Access Token: **15 phút**; Refresh Token: **7 ngày**. | Kiểm tra cấu hình JWT và thời điểm hết hạn. |
| NFR-08 | JWT Security | Hệ thống phải từ chối Token hết hạn hoặc không hợp lệ. | Trả về HTTP **401 Unauthorized**, không cho phép truy cập tài nguyên. | Kiểm tra phản hồi API và Security Log. |
| NFR-09 | Security | Tất cả dữ liệu xác thực phải được truyền qua kết nối an toàn. | Bắt buộc sử dụng **HTTPS/TLS 1.2+** cho mọi yêu cầu đăng nhập và xác thực. | Kiểm tra cấu hình SSL/TLS. |
| NFR-10 | Availability | Hệ thống phải duy trì khả năng phục vụ trong các đợt cao điểm. | Đảm bảo **99.9%** thời gian hoạt động (Uptime). | Theo dõi bằng công cụ giám sát hệ thống (Monitoring). |