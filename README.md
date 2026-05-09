Môn: Phát triển ứng dụng với mã nguồn mở-TEE0421
Lớp: 58KTPM

Bài tập 02:

SỬ DỤNG DJANGO ĐỂ TẠO WEB QUẢN LÝ TIỆM CẦM ĐỒ
TỔ CHỨC CSDL CHO HỆ THỐNG QUẢN LÝ TIỆM CẦM ĐỒ: viết tay ra giấy, lấy điện thoại chụp lại, upload ảnh lên github (đã nói về các nghiệp vụ trên lớp, ghi bảng)

SỬ DỤNG DOCKER TRÊN UBUNTU ĐỂ:

Mariadb : chứa csdl của hệ thống này
Phpmyadmin: để soi được csdl (chỉ để xem, ko cần tạo bảng từ đây, django sẽ làm hết)
Django: build 1 docker container (dùng Dockerfile): trên nền python, sử dụng django, nhớ mount thư mục để dễ edit, edit dùng: sudo nano ten_file
sau khi có 3 service này trong file docker-compose.yml :

run nó, cấu hình để Django nhận csdl mariadb (sửa file settings.py), cấu hình user login ban đầu, mô tả các bảng trong models.py, .... (đc phép sử dụng AI để làm) => KQ được trang admin, y/c đăng nhập, vào trang admin: cho phép thêm sửa xoá dữ liệu các bảng. các trường là khoá ngoại chỉ việc chọn text (mặc dù là csdl tại trường FK đó lưu ID của PK mà nó tham chiếu : sử dụng phpmyadmin để kiểm chứng)
chú ý kết hợp ssh để chạy lệnh tác động vào django và sudo nano để edit file.
sử dụng template (file html, sử dụng cú pháp jinja2), lấy context từ 1 view home_page, để tạo trang liệt kê các con nợ đến hạn mà chưa trả tiền!
sử dụng cloudflare tunnel để public kết quả lên 1 sub-domain => chụp kết quả
Hướng dẫn:

Tạo thư mục để chứa image tự buid cho django
Vào thư mục đó tạo file tên: Dockerfile (nội dung hỏi AI xem file này cần có nội dung gì, full comment cho từng dòng lệnh trong file này => mục tiêu kép: để hiểu và để hệ thống chạy được)
AI sẽ nói cần thêm file requirements.txt để cài các thư viện cho python (cài qua lệnh pip) => tạo file requirements.txt với nội dung tưng ứng, trong file này cũng comment được => comment xem thư viện nào dùng để làm gì
Sau mỗi lần sửa đỏi có thể phải chạy lệnh dạng : docker compose exec TÊN_SERVICE_DJANGO_CỦA_BẠN python manage.py migrate để tác động vào django (còn nhiều lệnh khác chứ ko luôn như này), để django thay đổi csdl hoặc thay đổi cấu hình.

## bài làm

 # 1 CSDL
 <img width="721" height="1280" alt="acfca102ae152f4b7604" src="https://github.com/user-attachments/assets/3eb0d88b-29d1-448b-8665-889b1dc4b963" />

 # 2 PM

 Tạo file docker-compose.yml Trong thư mục pawnshop-system/:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c050d1df-566c-4e20-849d-b1c9634203b1" />
 
 File django/requirements.txt
<img width="1485" height="762" alt="image" src="https://github.com/user-attachments/assets/ebe109a9-c287-4bb1-aece-3318d32b29bd" />

Build  
<img width="1163" height="704" alt="image" src="https://github.com/user-attachments/assets/ab0509db-5c16-41e3-b46a-c9ce1cf90a81" />

Cấu hình kết nối MariaDB (sudo nano config/settings.py)
<img width="1256" height="655" alt="image" src="https://github.com/user-attachments/assets/4a7072ce-497b-4aaa-9970-8267fa18b97d" />

Định nghĩa Models và đăng ký tên admin
<img width="1261" height="665" alt="Screenshot 2026-05-09 165737" src="https://github.com/user-attachments/assets/7fbe8b2d-73d3-48b0-832d-f520d82fa1a3" />
<img width="1265" height="654" alt="image" src="https://github.com/user-attachments/assets/63f2fa63-4a39-4dc0-a946-619e7bda6cca" />

Khởi chạy và Áp dụng CSDL
<img width="1271" height="639" alt="image" src="https://github.com/user-attachments/assets/e978bf50-0a8e-4e37-8d3b-6ce1440d6be1" />

tạo SQL mẫu 
<img width="1296" height="657" alt="image" src="https://github.com/user-attachments/assets/de802ea3-4b85-4d6e-9d31-a946b3d4c447" />
tạo VIEW & TEMPLATE và Tạo thư mục và file HTML
<img width="1260" height="641" alt="image" src="https://github.com/user-attachments/assets/b4130e80-d246-4f7e-93ea-4aed28dadaef" />
<img width="1260" height="652" alt="image" src="https://github.com/user-attachments/assets/8bcd368f-063f-47d6-8e50-0d92f8212fa7" />

nối URL 
<img width="1247" height="651" alt="image" src="https://github.com/user-attachments/assets/d9ae3450-f9a1-4361-8434-e13c8de545f8" />

CHẠY CLOUDFLARE TUNNEL
<img width="1254" height="659" alt="image" src="https://github.com/user-attachments/assets/c853282b-c289-4e6b-bfea-41bfef34f582" />
