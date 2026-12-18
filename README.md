# AITLU – HydroLab AI mô phỏng

Website mô phỏng tương tác của **HydroLab AI**: thí nghiệm dòng chảy qua đập tràn thực dụng, mặt cắt cong không chân không (Creager–Ofitserov) trong máng thủy lực.

## Tính năng
- Mô hình 3D xoay được (three.js) với dòng nước chuyển động
- Thanh trượt nhập thông số, kiểm tra dữ liệu đầu vào
- Tính lưu lượng `Q = m·b·√(2g)·H0^1.5` (có kể vận tốc tới gần), biểu đồ quan hệ Q–H và so sánh với số đo
- Phòng thí nghiệm có hotspot thiết bị, luồng trợ lý giải thích kết quả
- Bộ test kiểm chứng và biểu đồ Gantt tiến độ dự án 9 giai đoạn

> Số đo trong trang là dữ liệu mẫu, chưa phải số liệu thực của TLU.

![Xem trước 3D](3d-preview.png)

## Chạy trên máy
Trang là một file HTML tĩnh: mở `index.html` bằng trình duyệt là chạy (cần Internet để tải three.js và font).

## Xem online
Bật GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root), trang sẽ ở:
https://luuphamxuanphu-dotcom.github.io/AITLU/
