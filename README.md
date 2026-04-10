
## Giới thiệu
Bài lab xây dựng hệ thống mạng VoIP sử dụng giao thức SIP để thực hiện cuộc gọi đa phương tiện giữa các thiết bị trong mạng nội bộ. Hệ thống được triển khai trên môi trường ảo hóa VMware với máy chủ Asterisk/FreePBX và các client sử dụng Zoiper.

# VoIP SIP với Asterisk và Wireshark

## Mục tiêu
- Xây dựng hệ thống VoIP sử dụng giao thức SIP  
- Thực hiện cuộc gọi giữa hai thuê bao  
- Phân tích luồng báo hiệu SIP và dữ liệu RTP bằng Wireshark  
- Thay đổi dải địa chỉ IP và kiểm tra lại hoạt động hệ thống  

---

## Mô hình triển khai
Hệ thống gồm:
- 1 máy chủ SIP (Asterisk/FreePBX)
- 2 máy client sử dụng Zoiper
- Mạng nội bộ trong môi trường VMware

---

## Bước 1: Tạo máy ảo

### 1. Tạo máy Server
- Cài đặt hệ điều hành Linux (AsteriskNow/CentOS)
- Cấu hình địa chỉ IP cho server

### 2. Tạo máy Client
- Cài đặt hệ điều hành Windows
- Cài phần mềm Zoiper và Wireshark
- Cấu hình địa chỉ IP cho từng client

---

## Bước 2: Kiểm tra kết nối

- Từ các client thực hiện ping đến server  
- Kiểm tra kết nối giữa các client với nhau  
- Đảm bảo các máy có thể liên lạc trong cùng mạng  

---

## Bước 3: Cấu hình VoIP

- Truy cập giao diện quản trị server  
- Tạo các tài khoản SIP (ví dụ: 50a, 60b)  
- Trên Zoiper:
  - Nhập SIP Server  
  - Nhập username và password tương ứng  
- Kiểm tra trạng thái đăng ký (Registered)

---

## Bước 4: Thực hiện cuộc gọi

- Thực hiện cuộc gọi giữa hai client  
- Quan sát trạng thái cuộc gọi trên Zoiper  

---

## Bước 5: Bắt và phân tích gói tin

## Mô hình hệ thống

- **SIP Server**: 200.200.20.21 (Asterisk/FreePBX)
- **Client 1 (508)**: 200.200.20.23 (Zoiper)
- **Client 2 (608)**: 200.200.20.24 (Zoiper)

---

## Cài đặt hệ thống

### 1. Tạo máy chủ
- Cài đặt hệ điều hành Linux (AsteriskNow/CentOS)
- Cấu hình IP: `200.200.20.21`
- Cài đặt dịch vụ SIP (Asterisk/FreePBX)

### 2. Tạo máy Client
- Cài đặt Windows (XP/7)
- Cài đặt phần mềm:
  - Zoiper
  - Wireshark
- Cấu hình IP:
  - Client 1: `200.200.20.23`
  - Client 2: `200.200.20.24`

---

## Kiểm tra kết nối

Sử dụng lệnh:
ping 200.200.20.21
ping 200.200.20.23
ping 200.200.20.24


---

## Thực hiện cuộc gọi

- Client 1 (508) gọi Client 2 (608)
- Sử dụng Wireshark để bắt gói tin SIP và RTP

## Công cụ sử dụng

- VMware
- AsteriskNow / FreePBX
- Zoiper
- Wireshark
