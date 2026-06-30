1. Prompt thiết kế cho Antigravity
# ROLE
Act as a Senior Solution Architect, System Analyst và Performance Engineer với hơn 10 năm kinh nghiệm xây dựng hệ thống E-Commerce quy mô lớn. Bạn có chuyên môn về Software Architecture, Non-Functional Requirements (NFR), MySQL Performance Optimization, JWT Security và RESTful API.

# OBJECTIVE
Dựa trên toàn bộ source code Guai-api đã được Antigravity index, hãy xây dựng tài liệu Non-Functional Requirements (NFR) theo chuẩn SRS. Mục tiêu là xác định các yêu cầu phi chức năng có thể dùng làm tiêu chuẩn thiết kế, triển khai, kiểm thử hiệu năng và vận hành hệ thống trong môi trường production.

# CONTEXT
Hệ thống Guai-api là một nền tảng thương mại điện tử sử dụng:
- RESTful API.
- Spring Boot.
- MySQL.
- JWT Authentication.
- RBAC Authorization.
- Các endpoint tra cứu sản phẩm, quản lý giỏ hàng, đơn hàng và xác thực người dùng.

Hệ thống cần đáp ứng tốt trong các đợt cao điểm như Flash Sale, Black Friday hoặc các chiến dịch Marketing với lượng người dùng truy cập đồng thời lớn.

# CONSTRAINTS
Hãy xây dựng NFR theo chuẩn IEEE SRS và bắt buộc phân tích đầy đủ các nhóm sau:

1. Response Time
- Đề xuất thời gian phản hồi tối đa cho các endpoint tra cứu sản phẩm (GET /products, GET /products/{id}, tìm kiếm theo từ khóa).
- Phân biệt mục tiêu cho tải thông thường và tải cao điểm.
- Đưa ra chỉ số đo lường (ví dụ: P95, P99).

2. Database Performance (MySQL)
- Đề xuất chiến lược Indexing cho các bảng chính.
- Xác định các cột cần tạo Index (ví dụ: product_name, category_id, status, created_at...).
- Đề xuất Composite Index nếu phù hợp.
- Khuyến nghị tránh Full Table Scan.
- Đề xuất tối ưu truy vấn và phân trang.

3. JWT Performance & Security
- Xác định thời gian xử lý tối đa cho việc tạo và xác thực JWT.
- Đề xuất thời gian sống (TTL) của Access Token và Refresh Token.
- Đề xuất thuật toán ký phù hợp (ví dụ: HS256 hoặc RS256).
- Đề xuất cơ chế Refresh Token, Token Revocation, HTTPS, bảo vệ chống Replay Attack và Brute Force.
- Đưa ra các yêu cầu về Audit Logging.

Ngoài 3 nhóm trên, nếu phát hiện các NFR quan trọng khác (Availability, Scalability, Reliability, Monitoring...) thì bổ sung vào tài liệu.

Mỗi NFR phải có:
- NFR ID.
- Category.
- Requirement.
- Technical Metric.
- Priority (High/Medium/Low).
- Verification Method.

# OUTPUT FORMAT
Xuất kết quả dưới dạng bảng Markdown với các cột:

| NFR ID | Category | Requirement | Technical Metric | Priority | Verification Method |
2. Bảng tài liệu NFR (Markdown)

   NFR ID	Category	Requirement	Technical Metric	Priority	Verification Method
   NFR-001	Response Time	Endpoint GET /products phải phản hồi nhanh trong điều kiện tải thông thường.	P95 ≤ 300 ms, P99 ≤ 500 ms	High	Performance Test (JMeter/Gatling)
   NFR-002	Response Time	Endpoint GET /products/{id} phải trả về chi tiết sản phẩm với độ trễ thấp.	P95 ≤ 200 ms, P99 ≤ 400 ms	High	Load Test
   NFR-003	Response Time	Endpoint tìm kiếm sản phẩm theo từ khóa phải duy trì hiệu năng trong giờ cao điểm.	P95 ≤ 500 ms, P99 ≤ 800 ms	High	Stress Test
   NFR-004	Scalability	Hệ thống phải duy trì thời gian phản hồi khi lượng truy cập tăng đột biến (Flash Sale).	Hỗ trợ ≥ 1.000 request/giây mà vẫn đáp ứng các ngưỡng Response Time	High	Stress & Spike Test
   NFR-005	Database Performance	Tạo Index cho các cột thường xuyên truy vấn như product_name, category_id, status.	Thời gian truy vấn ≤ 100 ms với dữ liệu lớn	High	EXPLAIN ANALYZE, Benchmark
   NFR-006	Database Performance	Sử dụng Composite Index cho các truy vấn kết hợp (ví dụ: category_id + status, status + created_at).	Giảm Full Table Scan, tối ưu kế hoạch thực thi	High	Phân tích Execution Plan
   NFR-007	Database Performance	Các truy vấn danh sách phải sử dụng phân trang và tránh SELECT *.	Không thực hiện Full Table Scan trên bảng lớn	High	SQL Review, Load Test
   NFR-008	JWT Performance	Thời gian tạo Access Token phải nhỏ để không ảnh hưởng trải nghiệm người dùng.	Thời gian tạo JWT ≤ 50 ms	High	Performance Test
   NFR-009	JWT Performance	Thời gian xác thực JWT tại Security Filter phải tối ưu.	Thời gian xác thực ≤ 20 ms/request	High	Benchmark
   NFR-010	JWT Security	Access Token phải có thời gian sống ngắn, Refresh Token có thời gian sống dài hơn để cân bằng bảo mật và trải nghiệm.	Access Token: 15 phút; Refresh Token: 7 ngày	High	Security Review
   NFR-011	JWT Security	JWT phải được ký bằng thuật toán bảo mật mạnh và truyền qua HTTPS.	HS256 (Secret ≥ 256 bit) hoặc RS256; 100% HTTPS	High	Penetration Test
   NFR-012	JWT Security	Hệ thống phải hỗ trợ Token Revocation và phát hiện Replay Attack.	Token bị thu hồi không còn hiệu lực; ghi nhận sự kiện bất thường	High	Security Test
   NFR-013	Security	Ghi Audit Log cho các sự kiện đăng nhập, cấp phát, làm mới và thu hồi JWT.	100% sự kiện xác thực được ghi log	Medium	Log Audit
   NFR-014	Availability	Hệ thống phải đảm bảo tính sẵn sàng cao trong môi trường Production.	Uptime ≥ 99,9%/tháng	High	Monitoring
   NFR-015	Reliability	Hệ thống phải xử lý lỗi có kiểm soát và không làm mất dữ liệu giao dịch.	Tỷ lệ lỗi Server (HTTP 5xx) < 0,1%	High	Production Monitoring
   NFR-016	Monitoring	Thu thập và giám sát các chỉ số hiệu năng của API và cơ sở dữ liệu theo thời gian thực.	Theo dõi Response Time, CPU, RAM, Connection Pool, Slow Query	Medium	Dashboard Monitoring