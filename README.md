# AITLU – HydroLab AI

**Website mô phỏng thí nghiệm thủy lực: dòng chảy qua đập tràn thực dụng, mặt cắt cong không chân không.**

🌐 Chạy ngay trên trình duyệt: **https://luuphamxuanphu-dotcom.github.io/AITLU/**

![Mô hình 3D đập tràn trong máng thủy lực](3d-preview.png)

---

## 1. Giới thiệu dự án

**HydroLab AI** là dự án dự thi tại Trường Đại học Thủy lợi (TLU), kết hợp phòng thí nghiệm ảo, mô phỏng thủy lực và trợ lý học tập AI để sinh viên làm quen với thí nghiệm trước khi vào phòng thí nghiệm thật.

Dự án gồm **3 module**:

| Module | Vai trò |
|---|---|
| **VR Lab** (phòng thí nghiệm ảo) | Không gian phòng thí nghiệm có các điểm tương tác (hotspot) giới thiệu thiết bị: máng thủy lực, đập tràn, kim đo mực nước, đồng hồ lưu lượng… |
| **Simulation Engine** (bộ mô phỏng) | Tính toán thủy lực theo công thức chuẩn, kiểm tra dữ liệu nhập, vẽ biểu đồ và so sánh với số đo. |
| **AI Learning Assistant** (trợ lý AI) | Giải thích kết quả cho sinh viên. Nguyên tắc: **AI không tự tính**, mọi con số đều lấy từ bộ mô phỏng, AI chỉ diễn giải. |

Kế hoạch dự án: 09/12/2026 – 23/01/2027, chia 9 giai đoạn, 24 đầu việc (IT01–IT24) và 8 mốc bàn giao.

## 2. Thí nghiệm được mô phỏng

Đập tràn **thực dụng, mặt cắt hình cong không chân không**, mặt cắt định hình theo **Creager – Ofitserov**, đặt trong máng thủy lực.

Lưu lượng qua đập:

```
Q = m · b · √(2g) · H0^1.5        với  H0 = H + v0² / (2g)
```

- `m`: hệ số lưu lượng (mặc định 0,49)
- `b`: chiều rộng máng (m)
- `H`: cột nước thượng lưu trên đỉnh đập (m)
- `H0`: cột nước toàn phần, có kể vận tốc tới gần `v0`
- `g = 9,81 m/s²`

> ⚠️ Số đo trong bảng là **dữ liệu mẫu** để minh họa, chưa phải số liệu thực của phòng thí nghiệm TLU.

## 3. Nội dung website

1. **Mô hình 3D thời gian thực**: máng, đập và dòng nước chuyển động. Có các góc nhìn Phối cảnh, Mặt bên, Từ thượng lưu, Từ hạ lưu, Từ trên xuống, Sinh viên; nhân vật sinh viên cao 1,65 m đứng cạnh máng, ghi chép và chỉ vào đập (có nút ẩn/hiện); nút tạm dừng và chỉnh tốc độ dòng chảy.
2. **Thông số đầu vào**: thanh trượt cho chiều rộng máng `b`, chiều cao đập `P`, cột nước thiết kế `H_tk`, cột nước thượng lưu `H`, mực nước hạ lưu `h_h`, hệ số lưu lượng `m`. Dữ liệu sai phạm vi được cảnh báo ngay.
3. **Biểu đồ Q – H**: đường lý thuyết (Q tăng theo H0 mũ 1,5) và các điểm đo.
4. **Bảng số đo**: ghi điểm hiện tại vào bảng, xóa bảng, hiệu chỉnh hệ số theo số đo.
5. **Trợ lý AI**: luồng minh họa cách AI giải thích kết quả dựa trên số liệu của bộ mô phỏng.
6. **Bộ test kiểm chứng**: chạy ngay trên trang để kiểm tra công thức cho kết quả đúng.
7. **Phân tích dự án**: ba module và luồng dữ liệu, phân công trách nhiệm, rủi ro chính, mức ưu tiên kỹ thuật, biểu đồ Gantt 24 đầu việc và 8 mốc bàn giao.

## 4. Cách dùng

### Cách 1: Dùng online (khuyên dùng)
Mở **https://luuphamxuanphu-dotcom.github.io/AITLU/** bằng Chrome, Edge, Firefox hoặc Safari (máy tính hoặc điện thoại). Không cần cài gì.

### Cách 2: Chạy trên máy
1. Trên trang repo, bấm **Code → Download ZIP**, rồi giải nén.
   Hoặc dùng git: `git clone https://github.com/luuphamxuanphu-dotcom/AITLU.git`
2. Mở file `index.html` bằng trình duyệt (bấm đúp là được).
3. Cần có Internet để tải thư viện three.js và phông chữ.

Nếu muốn chạy qua máy chủ cục bộ:
```bash
cd AITLU
python -m http.server 8000
# rồi mở http://localhost:8000
```

### Thao tác trên trang
- **Xoay mô hình 3D**: kéo chuột (hoặc vuốt một ngón); **phóng to/thu nhỏ**: cuộn chuột (hoặc chụm hai ngón); **dịch chuyển**: chuột phải kéo.
- Kéo các **thanh trượt** để đổi thông số, mô hình và lưu lượng `Q` cập nhật ngay.
- Bấm **Ghi điểm vào bảng đo** để thêm điểm vào bảng và biểu đồ; **Về giá trị mặc định** để đặt lại.
- Giao diện tự chuyển sáng / tối theo cài đặt của máy.

## 5. Cấu trúc thư mục

```
AITLU/
├── index.html      # Toàn bộ website (HTML + CSS + JavaScript, một file)
├── 3d-preview.png  # Ảnh xem trước mô hình 3D
├── .nojekyll       # Để GitHub Pages phục vụ nguyên trạng
└── README.md
```

Công nghệ: HTML/CSS/JavaScript thuần, [three.js r128](https://threejs.org/) cho đồ họa 3D, phông Be Vietnam Pro.

## 6. Cập nhật website

Website được GitHub Pages phục vụ từ nhánh **`gh-pages`**. Sau khi sửa code trên `main`, đẩy lên cả hai nhánh:

```bash
git push origin main
git push origin main:gh-pages
```
