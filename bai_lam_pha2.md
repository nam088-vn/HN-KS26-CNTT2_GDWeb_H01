# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 07
- **Họ tên:** Nguyễn Thành Nam
- **Lớp:** CNTT2
- **Link repository:** https://github.com/nam088-vn/HN-KS26-CNTT2_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/dTjL7E3R1LEl

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tochanh/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [ ] .hero xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 2–5 (`img { width: 100%; height: 300px; }`) | Ở **mọi bề rộng từ 320px đến 1400px**, ảnh bị khóa cứng chiều cao `300px` không giữ tỉ lệ gốc nên méo hình (vì không có `height: auto`). Ví dụ ở **390px**: ảnh thẻ rộng ~317px (tỉ lệ 600×400 lẽ ra cao ~211px) bị kéo giãn dọc lên 300px; ảnh `.hero-img` rộng 351px (lẽ ra cao ~230px) cũng bị kéo cao 300px. Ở **768px**: ảnh `.hero-img` (311px) và ảnh thẻ (~298px) đều bị kéo cao thêm ~96–102px. Ngược lại ở **1280px–1400px**: ảnh `.hero-img` (rộng 518–540px, lẽ ra cao ~340–354px) bị ép dẹt xuống 300px. Ngoài ra `width: 100%` ép ảnh nhỏ phóng to vượt kích thước thật (dễ mờ), trái yêu cầu `max-width: 100%`. | Đổi thành `img { max-width: 100%; height: auto; }` để ảnh chỉ co nhỏ khi khung hẹp hơn và luôn giữ đúng tỉ lệ. |
| 2 | Dòng 17 (`flex-basis: 33.33%;` trong `@media (min-width: 1024px)`) | Ở bề rộng **từ 1024px trở lên** (1024px, 1280px, 1400px), dù sửa đúng thứ tự media query thì 3 thẻ vẫn không đứng vừa 1 hàng: `.card-list` có `gap: 1rem` (16px), nên 3 thẻ `33.33%` (99.99%) cộng 2 khoảng `gap` (32px) luôn vượt chiều rộng khung chứa ~31.9px (ví dụ ở 1024px: ~953.5px > 921.6px). Thẻ thứ 3 bị rớt xuống hàng dưới nên trang chỉ còn **2 thẻ mỗi hàng** thay vì 3 thẻ, và sai thông số `31%` đề yêu cầu. | Đổi `flex-basis: 33.33%;` thành `flex-basis: 31%;` (từ 1024px: `3 × 31% + 32px ≤ 100%`). |
| 3 | Dòng 15–33 (đặt `@media (min-width: 1024px)` ở dòng 15–19 **trước** `@media (min-width: 768px)` ở dòng 21–33) | Ở bề rộng **từ 1024px trở lên** (1024px, 1280px, 1400px), cả hai truy vấn `min-width: 1024px` và `min-width: 768px` đều đúng và cùng độ đặc hiệu (`.card`). Theo quy tắc Cascade, quy tắc viết sau thắng quy tắc viết trước, nên `flex-basis: 48%` trong khối `768px` ghi đè lên quy tắc trong khối `1024px` (kể cả sau khi đã sửa thành `31%`). Hậu quả là trên màn hình máy tính (≥ 1024px), khối dịch vụ chỉ hiển thị **2 thẻ mỗi hàng** (mỗi thẻ rộng 48%) thay vì 3 thẻ mỗi hàng. | Đảo thứ tự đúng nguyên tắc mobile-first: đặt `@media (min-width: 768px)` **trước**, `@media (min-width: 1024px)` **sau**. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1 thẻ|351px|Không|
| 768px |2 thẻ|332px|Không|
| 1280px |3 thẻ|357px|Không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Nếu ở 768px/1280px vẫn chỉ có 1 thẻ/hàng hoặc ở 390px bị cuộn ngang và .hero-text xếp ngang, nguyên nhân là do các lỗi từ Pha 1 trong style.css (.card-list thiếu display: flex;, .header-inner/.main-nav ul viết sai text-wrap: wrap; thay vì flex-wrap: wrap;, và .hero-text bị gắn nhầm display: flex;).
