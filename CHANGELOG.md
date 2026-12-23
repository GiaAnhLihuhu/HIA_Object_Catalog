# Changelog

Mọi thay đổi của HIA Object Catalog ghi ở đây, mục mới nhất ở trên cùng.
Mỗi lần sửa: thêm một mục `## [phiên bản] - YYYY-MM-DD` và ghi vào các nhóm **Thêm**, **Sửa**, **Bỏ**, **Dữ liệu**.
Trang web tự đọc file này: nút "Nhật ký thay đổi" trên header hiện nội dung, và phiên bản ở mục đầu tiên hiện cạnh nút.

## [1.4.2] - 2026-12-23

### Sửa
- Tab Animal: animation của Bird (cả 4 clip) và Capybara (Sleepy, Walk, Startled) trước đây chỉ là ảnh tĩnh vì lúc render, skinning không cập nhật sau mỗi lần lấy mẫu clip. Render lại bằng cách bake mesh từng khung, giờ cả 10 clip đều chuyển động.
- Ảnh động chạy đúng tốc độ clip (12 khung/giây, số khung theo độ dài clip thay vì cố định 12 khung).

### Dữ liệu
- `animals/frames.json`: lưu theo tên clip (Idle, Sneeze, Fly, Fall, Sleepy, Walk, Startled, FallHole, Hop); trạng thái dùng chung clip không còn lưu trùng.

## [1.4.1] - 2026-12-23

### Sửa
- Đồng bộ artifact Claude với thư mục repo: thư mục `HIA_Object_Catalog` là bản gốc, artifact nhận đúng các file trong thư mục (trừ `README.md`, `.nojekyll`) mỗi lần cập nhật.
- `index.html` dùng chung cho cả GitHub Pages và artifact (thêm thẻ thumbnail / mô tả của artifact, không ảnh hưởng GitHub Pages).

## [1.4.0] - 2026-12-23

### Thêm
- Bản chạy độc lập trên GitHub Pages (chuyển từ artifact Claude): `README.md`, `CHANGELOG.md`, `.nojekyll`.
- Nút "Nhật ký thay đổi" trên header, đọc trực tiếp `CHANGELOG.md`.

### Sửa
- Thẻ trong tab Animal thu nhỏ cùng cỡ thẻ tab Nền / Theme.
- Tab Animal: "Cơ chế chung" đưa lên đầu và trải hết chiều ngang.

## [1.3.0] - 2026-12-23

### Thêm
- Tab **Animal**: thẻ rút gọn cho `Animal_Capybara`, `Animal_Bird`, `Animal_Rabbit`; bấm vào xem chi tiết (animation 4 trạng thái, hành vi, thông số từ asset `Behavior_*` / `Species_*`, lưu ý đặt level).
- 3 object `Animal_*` vào tab Object, theme Common, có nhãn "Di chuyển" và link sang chi tiết Animal.

### Dữ liệu
- `data.json`, `support.json`: thêm 3 animal (kích thước theo collider capsule, màu đo trên ảnh render có ánh sáng).
- `img/c13.json`: ảnh 3 animal. `animals/animals.json`, `animals/frames.json`: mô tả và khung animation.

## [1.2.0] - 2026-12-22

### Thêm
- Tab **Nền / Theme**: 102 theme trong 47 `MapThemeDatabase`, render trong Unity bằng `GroundGenerator` + `TilePatternRules` (camera và ánh sáng theo `Game.unity`). Mỗi theme có ảnh toàn cảnh, lúc chơi, mép đất; swatch material; màu thực tế; độ nổi nhóm màu object (quy tắc 3.7).

### Bỏ
- Phần kiểm tra theo level (đếm level, cảnh báo `mapThemeID` sai, bộ lọc / sắp xếp theo level) trong tab Nền / Theme.

## [1.1.0] - 2026-12-04 → 2026-12-07

### Thêm
- Nhãn đỡ / chứa đo từ collider thật trong Unity (`support.json`), bộ lọc và chi tiết theo nhãn này.

## [1.0.0] - 2026-12-03

### Thêm
- Object Catalog bản đầu: 2.412 object từ `Prop Database.asset`, ảnh render, size, điểm, theme, pack, màu, bộ lọc và sắp xếp.
