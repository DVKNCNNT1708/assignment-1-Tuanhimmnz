# Service Boundary của nhóm

## 1. Thông tin nhóm

- Tên nhóm: A5
- Lớp: CNTT 17-08
- Thành viên: Dương Trọng Tuấn - 1771020715
- Service nhóm phụ trách: Analytics
- Sản phẩm tổng thể của lớp: Hệ thống dịch vụ tổng hợp và phân tích dữ liệu

## 2. Actor

Các actor tương tác với service Analytics gồm:

- Người dùng hệ thống
- Quản trị viên
- Các service khác trong hệ thống

## 3. System Boundary

Nhóm em phụ trách xây dựng phần Analytics Service trong hệ thống.

Phần nhóm kiểm soát:

- Thu thập dữ liệu từ các service khác
- Tổng hợp dữ liệu
- Phân tích dữ liệu
- Tạo báo cáo thống kê
- Cung cấp API trả kết quả phân tích

Phần nhóm chỉ tích hợp:

- Authentication Service
- Database Service
- API Gateway
- Các service cung cấp dữ liệu đầu vào

## 4. Service Boundary

Service Analytics có trách nhiệm:

- Nhận dữ liệu đầu vào từ các service khác
- Xử lý và tổng hợp dữ liệu
- Phân tích dữ liệu theo yêu cầu
- Trả kết quả phân tích qua API
- Cung cấp dữ liệu phục vụ dashboard hoặc báo cáo

Service Analytics không làm:

- Không quản lý tài khoản người dùng
- Không xử lý đăng nhập, đăng ký
- Không lưu trữ dữ liệu gốc thay cho các service khác
- Không trực tiếp hiển thị giao diện người dùng

## 5. Input / Output

### Input

- Dữ liệu người dùng
- Dữ liệu hoạt động của hệ thống
- Log hoặc dữ liệu thống kê
- Request từ API Gateway hoặc service khác

### Output

- Báo cáo phân tích
- Số liệu thống kê
- Kết quả tổng hợp dữ liệu
- Dữ liệu phục vụ dashboard

## 6. API dự kiến

| Method | Endpoint | Mục đích |
|---|---|---|
| GET | /health | Kiểm tra trạng thái service |
| GET | /analytics/statistics | Lấy dữ liệu thống kê tổng quan |
| GET | /analytics/report | Lấy báo cáo phân tích |
| POST | /analytics/process | Gửi dữ liệu để xử lý và phân tích |

## 7. Phụ thuộc service khác

Service này gọi đến:

- Database Service
- User Service
- Authentication Service
- API Gateway

Service khác gọi đến Analytics Service:

- Dashboard Service
- Reporting Service
- Admin Service

## 8. Sơ đồ minh họa

![alt text](<so do Service Boundary-1.jpg>)