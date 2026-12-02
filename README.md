# Mô phỏng Sát hạch Bay Hình Số 8 (2D / FPV)

Bài làm mô phỏng sân và bài thi sát hạch điều khiển UAV trên mặt phẳng 2D kết hợp góc nhìn thứ nhất (FPV Camera + OSD), chạy trực tiếp trên trình duyệt máy tính và điện thoại.

## 1. Cách chạy

- Mở trực tiếp file `index.html` bằng Chrome, Edge hoặc Safari (chạy độc lập offline, không cần cài thư viện ngoài hay server).
- Nếu test trên điện thoại, có thể kéo thả thư mục lên Netlify Drop hoặc GitHub Pages để mở qua đường link HTTPS.

## 2. Cơ sở pháp lý tham chiếu

Các thông số phân hạng và quy tắc chấm điểm trong bài được xây dựng theo quy định quản lý UAV hiện hành tại Việt Nam:

- **Luật Phòng không nhân dân 2024** (hiệu lực 01/07/2025).
- **Nghị định 288/2025/NĐ-CP** (05/11/2025):
  - **Hạng A (VLOS):** MTOW từ `0,25 kg` đến dưới `2 kg`, mức đạt `>= 70/100` điểm. Cấu hình mẫu: `STEM/VLOS Mini`, sân `24m x 16m`, bán kính số 8 `R = 3,5m`, bãi đáp `1,6m x 1,6m`.
  - **Hạng B (BVLOS / hạng nặng):** MTOW từ `2 kg` trở lên, mức đạt `>= 80/100` điểm. Cấu hình mẫu tham chiếu **RtR Hera** (khối lượng rỗng `15,5 kg`, MTOW `30,5 kg`, kích thước bung `1,0m x 1,1m x 0,62m`), sân `40m x 25m`, bán kính số 8 `R = 5,5m`, bãi đáp `3m x 3m`.
- **Quyết định 2426/QĐ-BQP** (13/05/2026): Quy trình sát hạch thực hành và yêu cầu lưu trữ nhật ký bay (Flight Log) / dữ liệu đo xa để đối chiếu.

## 3. Các chức năng chính

1. **Bản vẽ 2D:** Mặt bằng sân sát hạch theo tỉ lệ mét gồm 10 hạng mục (hành lang quỹ đạo, cọc tiêu, bãi đáp H-Pad, vùng đệm Geofence, đường an toàn Safety Line, Pilot Box, khu Giám khảo/GCS, khu Pin & PCCC, cột đo gió, trạm RTK). Hỗ trợ bật/tắt lớp hiển thị và chạm để xem thông số.
2. **Mô phỏng bay (2D / FPV):**
   - **3 góc nhìn:** Chia đôi (`2D + FPV`), `Chỉ 2D`, và `Chỉ FPV (Góc nhìn 1)`. Camera FPV dựng bằng phép chiếu phối cảnh 3D trực tiếp từ mũi drone (nghiêng theo `pitch/roll` thật, hiển thị mặt sân, bãi H-Pad, cọc tiêu cao 2.2m, vòng cổng 3D ở độ cao chuẩn và lớp OSD la bàn/độ cao/tốc độ).
   - **Chế độ bay & Vật lý:** Hỗ trợ `GPS Hold` (tự phanh) và `Angle / Stabilize` (giữ quán tính ngang thật + hiệu ứng đệm mặt đất Ground Effect khi bay thấp < 1m), nhiễu gió ngang (0 / 3.5 / 8 m/s).
   - **Điều khiển:** Hỗ trợ **tay cầm điều khiển USB (Web Gamepad API - Mode 2)**, 2 cần ảo cảm ứng đa điểm trên điện thoại, bàn phím (`W/S`, `A/D`, phím mũi tên) trên PC và chế độ bay mẫu tự động.
   - **Chấm điểm tự động thang 100:** Kiểm tra trình tự 4 bước (Checklist -> Cất cánh -> Qua chuỗi cổng -> Hạ cánh tại H-Pad); trừ điểm khi lệch độ cao/hành lang/tốc độ; loại trực tiếp khi va chạm cọc tiêu, rơi ngoài bãi đáp, vượt Geofence hoặc bay qua Safety Line.
3. **Sơ đồ & Import (Track Editor):**
   - Tải ảnh vẽ 2D (`.png` / `.jpg`) làm lớp nền (chỉnh được độ mờ) rồi chấm điểm trực tiếp lên sân để tạo đường bay, dời H-Pad, thêm cọc tiêu.
   - Hỗ trợ nạp file **`.svg`**: tự động bóc tách tọa độ đường bay từ thẻ `<path>` / `<polyline>` và co giãn vừa khít vào vùng bay an toàn.
   - Có sẵn 3 mẫu nhanh (`Số 8 chuẩn`, `Chữ S`, `Hình vuông 4 góc`) và hỗ trợ **Xuất / Nạp sơ đồ `.json`** để dùng lại cho nhiều đề thi khác nhau.
4. **Nhật ký & Replay:**
   - Ghi mẫu telemetry mỗi `100ms` (`t, x, y, z, yaw, speed, score, phase, err`).
   - Phát lại đường bay thực tế đè lên đường chuẩn kèm biểu đồ độ cao theo thời gian.
   - Xuất file `JSON` (kèm mã hash kiểm tra toàn vẹn) và `CSV`.

## 4. Ghi chú mở rộng sang Unity / Backend

Cấu trúc code tách riêng phần cấu hình thiết bị (`PROFILES`), dữ liệu sơ đồ (`track`), vòng lặp vật lý (`stepSimulation`), bộ chiếu camera (`drawFPVView`) và bộ ghi log, giúp dễ chuyển đổi sang Unity (C# / `ScriptableObject` / `Rigidbody` 6-DOF + Input System) và kết nối backend (Node.js/.NET + SQL) để xác thực kết quả và lưu bảng xếp hạng.
