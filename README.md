# Thư Quán: bản phát hành

Repo này chỉ chứa bản phát hành của app Thư Quán (bản sideload, Android).

- **Tải về:** mục [Releases](../../releases). Chọn APK theo máy: `arm64-v8a` (đa số
  điện thoại), `armeabi-v7a` (máy cũ 32-bit), `x86_64` (giả lập).
- **Tự cập nhật:** app đọc `latest.json` ở đây, báo khi có bản mới, tải APK, kiểm
  sha256 rồi mở trình cài đặt. Cài đè được, không mất dữ liệu.

Bản trên Google Play cập nhật qua Play, không dùng repo này.

## latest.json

```json
{
  "version": "1.1.6",
  "date": "2026-12-06",
  "notes": "Ghi chú phát hành",
  "apk": {
    "arm64-v8a":   { "url": "https://github.com/…/releases/download/v1.1.6/thuquan-1.1.6-arm64-v8a.apk", "sha256": "…", "size": 0 },
    "armeabi-v7a": { "url": "…", "sha256": "…", "size": 0 },
    "x86_64":      { "url": "…", "sha256": "…", "size": 0 }
  }
}
```

Có thể thêm `"universal"` làm dự phòng cho ABI khác. File này do
`tool/release.dart` của repo app sinh ra, đừng sửa tay.
