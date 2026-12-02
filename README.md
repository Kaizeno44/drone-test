# Mô phỏng Sát hạch Bay Hình Số 8 (2D / 3D / VLOS)

Bài làm mô phỏng sân và bài thi sát hạch điều khiển UAV hình số 8 bám sát đúng kích thước bản vẽ sa hình chuẩn **30m × 20m**, chạy trực tiếp trên trình duyệt máy tính và điện thoại.

## 1. Cách chạy

- Mở trực tiếp file `index.html` bằng Chrome, Edge hoặc Safari (chạy độc lập offline, không cần cài thư viện ngoài hay server).
- Link chạy trực tuyến (GitHub Pages): `https://kaizeno44.github.io/drone-test/`

## 2. Thông số sa hình & Cơ sở pháp lý Việt Nam

Các thông số hình học và quy tắc chấm điểm bám sát bản vẽ sa hình chuẩn và quy định quản lý UAV hiện hành (Luật Phòng không nhân dân 2024, Nghị định 288/2025/NĐ-CP, Quyết định 2426/QĐ-BQP):

- **Khu thao tác tối thiểu:** `30m × 20m` (tọa độ `X: -15..+15m`, `Y: 0..20m`).
- **Bãi cất/hạ cánh chính `H`:** Hình tròn **`Ø 3m`** tại gốc tọa độ **`(0; 0)`** ngay trên đường an toàn đỏ.
- **Hai bãi đáp phụ `H1`, `H2`:** Hình vuông **`2m × 2m`** tại `(-5; 18)` và `(5; 18)`.
- **Hai vòng hình số 8:** Đường kính mỗi vòng **`Ø 12m`** (`R = 6m`), bề rộng hành lang vàng **`3m`** (`±1,5m`), 7 điểm mốc chuẩn: `P1(-6;14)`, `P2(-12;8)`, `P3(-6;2)`, `P4(0;8)`, `P5(6;14)`, `P6(12;8)`, `P7(6;2)`.
- **Trang bị sân sát hạch:** `Vị trí đứng thí sinh` (sau đường tâm), `Bục SHV, GSV cao >= 2,0m`, `CAM1`, `CAM2`, `CAM3`, `Đo gió`.
- **Phân hạng thiết bị mẫu:**
  - **Hạng B (`>= 2 kg`, đạt `>= 80/100đ`):** Tham chiếu **RtR Hera** (`15,5 / 30,5 kg`, sải cánh `1,1m`, độ cao thi `3–5m`).
  - **Hạng A (`0,25 – <2 kg`, đạt `>= 70/100đ`):** Tham chiếu **STEM/VLOS Mini** (`1,2 kg`, độ cao thi `2,5–4,5m`).

## 3. Các chức năng chính

1. **Bản vẽ 2D:** Mặt bằng tỉ lệ chuẩn `30m × 20m` với đầy đủ `H`, `H1/H2`, `P1–P7`, `CAM1–3`, `Bục SHV/GSV`, `Đo gió`; bật/tắt lớp hiển thị và chạm để xem thông số.
2. **Mô phỏng bay (2D / VLOS / Chase / FPV):**
   - **4 góc nhìn:** `Thí sinh (VLOS)` (đứng ngay vị trí thí sinh nhìn ra bãi tập), `Góc nhìn 3 (Chase)`, `FPV (Góc 1)`, và `2D + 3D` chia đôi. Hỗ trợ kéo xoay camera trực tiếp, nút `Soi bãi H` và `Reset Cam`.
   - **Bãi tập 3D thực tế:** Mặt sân nhựa đường có vạch sơn số 8, cọc tiêu chóp nón giao thông, cọc tâm có cờ, cột đo độ cao 5m, cột gió Windsock, bãi `H / H1 / H2` và tâm chiếu bụng drone xuống mặt sân.
   - **Điều khiển:** Hỗ trợ tay cầm USB (`Web Gamepad API` cho Xbox/PS và Radio Drone AETR/TAER), 2 cần ảo Mode 2 trên điện thoại, bàn phím (`W/S` độ cao, `A/D` xoay, phím mũi tên di chuyển, `R` hạ cánh khẩn RTH) và chế độ bay mẫu tự động.
3. **Sơ đồ & Import:** Nạp ảnh vẽ 2D (`.png`/`.jpg`) làm nền hoặc file `.svg` tự bóc tách đường bay, chỉnh điểm trực tiếp và xuất/nạp sơ đồ `.json`.
4. **Nhật ký & Replay:** Lưu mẫu telemetry mỗi `100ms`, phát lại quỹ đạo đè lên đường chuẩn kèm biểu đồ độ cao, xuất file `JSON` (kèm mã hash kiểm tra toàn vẹn) và `CSV`.
