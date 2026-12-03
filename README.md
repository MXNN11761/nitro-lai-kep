# Nitro Lãi Kép

Theo dõi vốn lãi kép theo ngày / tuần / tháng / quý, tính thời gian đạt mục tiêu.
Một file HTML duy nhất, không cần cài đặt.

## Các file
| File | Vai trò |
|---|---|
| `index.html` | Ứng dụng |
| `version.json` | Số phiên bản. Đổi số này khi cập nhật để mọi thiết bị hiện thông báo "Có phiên bản mới" |
| `manifest.webmanifest`, `sw.js`, `icon-*.png`, `apple-touch-icon.png` | Cài lên điện thoại như ứng dụng, mở được khi mất mạng |

## Dữ liệu và đồng bộ
- Dữ liệu lưu trên trình duyệt (`localStorage`: `nitro-laikep-v1`).
- Đồng bộ nhiều thiết bị qua **GitHub Gist bí mật**, file `nitro-lai-kep.json`. Token chỉ lưu trên từng trình duyệt (`nitro-gh-sync`), không nằm trong repo hay Gist.
- **Không đưa token hay file sao lưu .json lên repo này.**

## Cập nhật phiên bản
1. Thay `index.html` bằng bản mới (giữ nguyên tên).
2. Sửa `version` trong `version.json` cho khớp `APP_VERSION` trong `index.html`.
3. Đổi `CACHE` trong `sw.js` (ví dụ `nitro-v5`).
4. Commit (hoặc nhờ Claude đẩy lên). Sau 1–2 phút GitHub Pages cập nhật; các thiết bị sẽ hiện nút "Tải lại để cập nhật".
