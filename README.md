# Đêm Giáng sinh · ASCII

Trang web gửi lời chúc Giáng sinh. Cả khung cảnh được vẽ bằng ký tự ASCII và chuyển động liên tục: ông già Noel và tuần lộc bay dưới trăng, cây thông, người tuyết, cực quang, tuyết rơi.

Viết lời chúc, chọn nhạc, thêm ảnh rồi gói lại. Ông già Noel sẽ thả hộp quà xuống, người nhận bấm vào hộp để mở.

Trang là web tĩnh: chỉ có HTML, CSS và JavaScript, không cần server riêng, cơ sở dữ liệu hay bước build.

## Tính năng

- **Lời chúc trong link:** lời chúc, tên người gửi, người nhận và bài nhạc có sẵn nằm ngay trong link. Gửi link là xong.
- **Nhạc:** 10 bài có sẵn, hoặc dùng tệp nhạc của bạn. Chọn được giây bắt đầu và nghe thử.
- **Ảnh 3D:** tối đa 24 ảnh mỗi món quà, có 5 kiểu hiển thị và khung xem thử:
  - Ảnh xoay vòng (vũ trụ)
  - Vòng xoay 3D
  - Quả cầu ảnh
  - Cây thông ảnh
  - Ảnh rơi như tuyết
- **Tải thiệp HTML:** gói lời chúc, ảnh và nhạc vào một tệp, mở được mà không cần mạng.
- **Mở lại quà:** đóng thư xong, hộp quà vẫn ở lại để mở tiếp.
- Dùng được trên máy tính và điện thoại.

## Cách dùng

### Gửi quà

1. Bấm **[Tạo lời chúc]** ở góc dưới bên phải.
2. Điền người nhận, lời chúc (tối đa 400 ký tự) và tên bạn.
3. Mở mục **Nhạc và ảnh** nếu muốn thêm nhạc hoặc ảnh. Có từ 2 ảnh trở lên thì chọn được kiểu hiển thị.
4. Bấm **[Gói quà]**, rồi gửi theo bảng dưới đây.

| Món quà có | Cách gửi |
| --- | --- |
| Lời chúc, có hoặc không có nhạc trong danh sách | **[Sao chép link]** rồi gửi link |
| Ảnh hoặc tệp nhạc riêng | **[Tải thiệp HTML]** rồi gửi tệp `thiep-giang-sinh.html` |

> **Lưu ý:** ảnh và tệp nhạc riêng chỉ lưu trong trình duyệt của bạn, không được tải lên đâu cả. Link không mang theo được chúng, nên với món quà này trang chỉ hiện nút tải thiệp. Đừng gửi địa chỉ trên thanh trình duyệt, vì người nhận sẽ chỉ thấy lời chúc.

### Xem quà

Bấm vào hộp quà để mở. Với quà có nhiều ảnh:

- **Kéo** để xoay. Hất nhanh thì ảnh quay nhanh và đổi chiều theo tay.
- **Bấm vào ảnh** để phóng to, bấm lần nữa để thu lại.
- **[Ẩn thư]** để xem ảnh toàn khung. Người nhận cũng đổi được kiểu hiển thị.

### Phím tắt

| Phím | Tác dụng |
| --- | --- |
| `G` | Tạo lời chúc |
| `M` | Chọn nhạc nền |
| `Space` | Tạm dừng hoặc chạy tiếp (cảnh, hoặc vòng ảnh khi đang xem ảnh) |
| `←` `→` | Ảnh trước, ảnh sau |
| `F` | Toàn màn hình |
| `Esc` | Thu ảnh lại hoặc đóng thư |

## Chạy trên máy

Cần Python 3. Mở terminal trong thư mục dự án rồi chạy:

```bash
python3 -m http.server 8000
```

Sau đó mở <http://localhost:8000>. Trên Windows, dùng `python` thay cho `python3`.

Máy chủ này không hỗ trợ tua, nên nhạc có thể phát từ đầu bài thay vì từ giây đã chọn.

## Deploy

Đưa nguyên thư mục lên dịch vụ lưu trữ web tĩnh bất kỳ, không cần lệnh build.

**GitHub Pages**

1. Đẩy dự án lên một repository trên GitHub.
2. Vào **Settings → Pages**.
3. Ở **Source**, chọn **Deploy from a branch**, chọn nhánh chính và thư mục `/ (root)`, rồi bấm **Save**.
4. Chờ vài phút, trang sẽ có ở `https://<tên-tài-khoản>.github.io/<tên-repo>/`.

**Cloudflare Pages, Netlify:** kết nối repository, để trống lệnh build và đặt thư mục xuất là thư mục gốc.

## Thêm hoặc bớt nhạc

1. Chép tệp MP3 vào `assets/music/`.
2. Trong `index.html`, tìm `const tracks = new Map([` và thêm một mục:

   ```js
   ["ten-bai-hat", { title: "Tên bài hát · Ca sĩ", start: 0, file: "Tên tệp.mp3" }],
   ```

- `ten-bai-hat` là mã riêng của bài, nằm trong link. Đừng đổi mã sau khi đã gửi link, vì link cũ sẽ mất nhạc.
- `start` là giây bắt đầu phát.
- `file` phải khớp hoàn toàn với tên tệp, kể cả dấu và chữ hoa.

Muốn bỏ một bài thì xoá cả mục trong `tracks` lẫn tệp MP3.

## Cấu trúc

```text
index.html       Toàn bộ trang: giao diện, cảnh ASCII và xử lý quà
assets/music/    Các bài nhạc có sẵn
```

## Bản quyền nhạc

Các bài hát trong `assets/music/` thuộc về tác giả và đơn vị phát hành của chúng. Trước khi đưa trang lên công khai, hãy xin phép sử dụng hoặc thay bằng nhạc được phép dùng tự do.
