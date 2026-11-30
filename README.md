# Việc & Nhật ký

Ứng dụng web nhỏ gọn để **quản lý công việc** và **viết nhật ký** mỗi ngày. Không cần cài đặt, không cần server, không cần tài khoản. Dữ liệu được lưu ngay trong trình duyệt của bạn.

<!-- Thêm ảnh chụp màn hình vào thư mục dự án rồi bỏ dấu chú thích ở dòng dưới:
![Ảnh minh họa](screenshot.png)
-->

**Dùng thử ngay:** https://TEN-GITHUB-CUA-BAN.github.io/viec-va-nhat-ky/

## Tính năng

**Công việc**
- Thêm, sửa, xóa, đánh dấu hoàn thành
- Mức ưu tiên (cao / vừa / thấp) và hạn hoàn thành, tự báo "Quá hạn"
- Ngày hẹn chỉ được chọn **từ hôm nay trở đi** (không chọn được ngày trong quá khứ)
- Lọc theo trạng thái, tìm kiếm, thanh tiến độ
- Tự sắp xếp: việc chưa xong lên trước, hạn gần lên trước

**Nhật ký**
- Viết nhật ký theo ngày kèm tâm trạng (5 mức)
- Sửa, xóa, tìm kiếm trong nhật ký

**Chung**
- Dữ liệu tự lưu bằng `localStorage`, tải lại trang vẫn còn
- Xuất / nhập dữ liệu ra file JSON để sao lưu
- Giao diện sáng / tối (tự theo hệ điều hành, có nút chuyển)
- Responsive, dùng được trên điện thoại, hỗ trợ bàn phím và trình đọc màn hình

## Yêu cầu

- Một trình duyệt hiện đại: Chrome, Edge, Firefox, Safari bản mới.
- Không cần Node.js, Python hay bất kỳ thư viện nào để chạy (cách 1 bên dưới).
- Cần Internet **chỉ để tải font Be Vietnam Pro** từ Google Fonts. Khi không có mạng, ứng dụng vẫn chạy bình thường với font mặc định của hệ thống.

## Tải về

**Cách 1: dùng Git**

```bash
git clone https://github.com/TEN-GITHUB-CUA-BAN/viec-va-nhat-ky.git
cd viec-va-nhat-ky
```

**Cách 2: tải file ZIP (không cần cài Git)**

1. Mở trang repository trên GitHub.
2. Bấm nút xanh **Code**, chọn **Download ZIP**.
3. Giải nén file vừa tải. Bạn sẽ có một thư mục chứa `index.html`.

## Chạy ứng dụng

**Cách 1: mở trực tiếp (đơn giản nhất)**

Nhấp đúp vào file `index.html`, hoặc kéo file đó vào cửa sổ trình duyệt. Xong.

**Cách 2: chạy bằng server cục bộ (không bắt buộc)**

Chọn một trong các cách sau, chạy trong thư mục dự án, rồi mở địa chỉ hiện ra trong trình duyệt:

```bash
# Có Python (macOS / Linux: python3, Windows: python hoặc py)
python3 -m http.server 8000
# rồi mở http://localhost:8000
```

```bash
# Có Node.js
npx serve .
```

Hoặc dùng tiện ích **Live Server** trong VS Code: bấm chuột phải vào `index.html` → *Open with Live Server*.

## Hướng dẫn sử dụng

**Thêm một việc cần làm**
1. Nhập tên việc ở ô trên cùng.
2. Chọn mức ưu tiên và, nếu muốn, chọn **Hạn** (từ hôm nay trở đi).
3. Bấm **Thêm việc**.

Tích vào ô vuông bên trái để đánh dấu đã xong. Bấm **Sửa** để đổi nội dung, **Xóa** để xóa. Dùng các nút *Tất cả / Đang làm / Đã xong* và ô tìm kiếm để lọc danh sách.

> Nếu một việc đã quá hạn từ trước, bạn vẫn sửa được tên và mức ưu tiên mà giữ nguyên hạn cũ. Muốn đổi hạn thì phải chọn ngày từ hôm nay trở đi.

**Viết nhật ký**
1. Chuyển sang tab **Nhật ký**.
2. Chọn ngày (mặc định là hôm nay, có thể chọn ngày đã qua), chọn tâm trạng, viết nội dung.
3. Bấm **Lưu nhật ký**.

**Sao lưu và chuyển dữ liệu sang máy khác**
- **Xuất dữ liệu** (cuối trang): tải về file `viec-va-nhat-ky-<ngày>.json`.
- **Nhập dữ liệu**: chọn lại file JSON đó. Lưu ý: dữ liệu hiện tại sẽ bị **thay thế**.

## Về dữ liệu của bạn

- Mọi dữ liệu nằm trong `localStorage` của trình duyệt, **không gửi đi đâu cả**.
- Dữ liệu gắn với từng trình duyệt và từng địa chỉ. Mở bằng `file://...`, `http://localhost:8000` hay trang GitHub Pages sẽ cho ra các kho dữ liệu **riêng biệt**. Hãy dùng Xuất / Nhập nếu muốn chuyển qua lại.
- Xóa dữ liệu duyệt web, hoặc dùng chế độ ẩn danh, sẽ làm mất dữ liệu. Nên xuất file sao lưu định kỳ.
- Không nên mở ứng dụng ở nhiều tab cùng lúc. Tab nào lưu sau sẽ ghi đè tab lưu trước.

## Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Mở `index.html` nhưng giao diện trống hoặc không bấm được | Kiểm tra bạn đã giải nén toàn bộ thư mục (cần cả `css/` và `js/` nằm cạnh `index.html`). Không tách riêng file `index.html` ra khỏi thư mục. |
| Tải lại trang là mất dữ liệu | Trình duyệt đang chặn hoặc tự xóa `localStorage` (chế độ ẩn danh, cài đặt xóa cookie khi đóng). Dùng cửa sổ thường và cho phép lưu dữ liệu trang web. |
| Không chọn được ngày trong quá khứ | Đây là chủ ý: ngày hẹn của công việc chỉ nhận từ hôm nay trở đi. |
| Nhập dữ liệu báo lỗi | Chỉ nhập file `.json` được xuất từ chính ứng dụng này, và không sửa tay file đó. |
| Font chữ khác ảnh minh họa | Máy không có Internet nên không tải được font; ứng dụng dùng font hệ thống thay thế. |

## Cấu trúc thư mục

```
viec-va-nhat-ky/
├── index.html        # Khung giao diện
├── css/
│   └── style.css     # Toàn bộ giao diện + chế độ sáng/tối
├── js/
│   ├── utils.js      # Hàm tiện ích (tạo phần tử DOM an toàn, xử lý ngày)
│   ├── storage.js    # Đọc/ghi localStorage, làm sạch dữ liệu
│   ├── tasks.js      # Chức năng công việc (gồm kiểm tra ngày hẹn)
│   ├── journal.js    # Chức năng nhật ký
│   └── main.js       # Khởi động, chuyển tab, giao diện tối, xuất/nhập dữ liệu
├── README.md
├── LICENSE
└── .gitignore
```

## Công nghệ

HTML5, CSS3 (CSS variables, Grid, Flexbox), JavaScript thuần (ES6+, không dùng framework hay thư viện).

## Tự đăng lên GitHub Pages

1. Fork repository này, hoặc tạo repository mới và đẩy code lên nhánh `main`.
2. Vào **Settings → Pages**, ở mục *Build and deployment* chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, bấm **Save**.
3. Sau 1–2 phút, ứng dụng chạy tại `https://<tên-github>.github.io/<tên-repo>/`.

## Hướng phát triển

- Thêm nhãn (tag) cho công việc, kéo thả để sắp xếp
- Thống kê tâm trạng theo tuần bằng biểu đồ
- Chuyển sang PWA để dùng offline và cài lên điện thoại
- Viết lại bằng React hoặc TypeScript để luyện tập

## Giấy phép

MIT. Xem file [LICENSE](LICENSE).
