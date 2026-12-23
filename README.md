# HIA_Object_Catalog
Object Catalog for game Hunt It All

Catalog object 3D, animal và nền (ground theme) của game Hole Eat Bird / Hunt It All. Trang web tĩnh, chạy bằng GitHub Pages.

## Tab

| Tab | Nội dung | Dữ liệu |
|---|---|---|
| Object | 2.415 object trong `Prop Database.asset`: ảnh, size, điểm, theme, màu, nhãn đỡ / chứa | `data.json`, `support.json`, `img/c00.json` … `img/c13.json` |
| Nền / Theme | 102 theme nền render từ Unity | `ground/themes.json`, `ground/thumbs.json`, `ground/d_<theme>.json` |
| Animal | Object di chuyển `Animal_*` và hành vi | `animals/animals.json`, `animals/frames.json` |

Ảnh nằm trong các file JSON dưới dạng base64 WebP, trang tải dần khi cuộn.

## Chạy thử trên máy

Trang dùng `fetch()` nên không mở trực tiếp `index.html` bằng `file://` được. Chạy một server tĩnh trong thư mục này:

```bash
python3 -m http.server 8000
# mở http://localhost:8000
```

## Đưa lên GitHub Pages

1. Commit toàn bộ thư mục (kể cả `.nojekyll`) lên repo.
2. GitHub → Settings → Pages → Source: *Deploy from a branch*, chọn branch (ví dụ `main`) và thư mục `/ (root)`.
3. Trang chạy ở `https://giaanhlihuhu.github.io/HIA_Object_Catalog/`.

Link trực tiếp tới tab: thêm `#nen` (Nền / Theme) hoặc `#animal` (Animal) vào cuối URL.

## Đồng bộ với artifact Claude

Thư mục này là **bản gốc**. Artifact "Hole Eat Bird – Object Catalog" trên claude.ai (https://claude.ai/artifact/XvDa6oVqNCxU2anFjDUdtg) là bản sao, chứa đúng các file ở đây trừ `README.md` và `.nojekyll`. Artifact không đọc trực tiếp được GitHub, nên mỗi lần sửa thì sửa ở thư mục này trước rồi đưa cùng file lên artifact; nhờ Claude cập nhật thì Claude làm cả hai bước.

## Khi cập nhật

- Thay file dữ liệu tương ứng (xem bảng trên), giữ đúng tên file và cấu trúc JSON.
- **Ghi vào `CHANGELOG.md`**: thêm mục mới ở trên cùng dạng `## [x.y.z] - YYYY-MM-DD`, chia nhóm Thêm / Sửa / Bỏ / Dữ liệu. Phiên bản ở mục đầu tiên hiện trên header trang.
- Tăng phiên bản: đổi giao diện hoặc thêm tính năng → tăng số giữa; chỉ cập nhật dữ liệu hoặc sửa nhỏ → tăng số cuối.
