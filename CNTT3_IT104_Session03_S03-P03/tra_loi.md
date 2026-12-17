| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn `div` | 0 vùng | không báo lỗi hay cảnh báo nhưng mở elements chỉ thấy toàn `div` mở cả Accessibility | không thấy khác gì nhau |
| B | 5 | 5 vùng (banner,navigation,main,complementary,contentinfo) | không báo lỗi hay cảnh báo | Gốc để so |
| C | 4 | 3 vùng (banner,navigation,main) | không báo lỗi hay cảnh báo | không thấy khác gì nhau |

Trả lời:
-Ở bản B, <aside> và <footer> là con trực tiếp của <body>, nên trình duyệt tạo ra đủ các vùng trợ năng: banner (<header>), navigation (<nav>), main (<main>), complementary (<aside>), và contentinfo (<footer>).

-Ở bản C, <aside> bị lồng vào trong <article> và <footer> bị lồng vào trong <main>. Khi bị đặt sai cấp cha-con như vậy, <footer> nằm trong <main> mất vai trò vùng contentinfo, khiến số lượng vùng cấp trang bị giảm đi.
-Trình kiểm W3C chỉ kiểm tra cú pháp HTML hợp lệ
-Chọn giữ lại bản B. Vì bản B dùng đúng thẻ ngữ nghĩa HTML5, đặt các thẻ đúng cấp cha-con nên tạo đủ 5 vùng trong cây trợ năng giúp trình đọc màn hình dễ điều hướng, đồng thời hợp lệ cú pháp và không báo lỗi trên trình kiểm W3C.