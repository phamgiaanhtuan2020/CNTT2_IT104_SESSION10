# Kết quả đối chiếu bài N4
## 390 px (điện thoại)
- Thẻ 1 (126 loài cá nước ngọt): rộng 171 px, cao 109.2 px
- Thẻ 2 (2 lần cho cá ăn mỗi ngày): rộng 171 px, cao 109.2 px
- Thẻ 3 (1 bể chạm tay, xuống dòng): rộng 358 px, cao 86.8 px
## 1280 px (máy tính)
- Thẻ 1 (126 loài cá nước ngọt): rộng 405.3 px, cao 86.8 px
- Thẻ 2 (2 lần cho cá ăn mỗi ngày): rộng 405.3 px, cao 86.8 px
- Thẻ 3 (1 bể chạm tay): rộng 405.3 px, cao 86.8 px
## Vì sao các thẻ cùng hàng cao bằng nhau mà không cần đặt `height`
.stats là flex container và giữ giá trị mặc định align-items: stretch, nên các thẻ trên cùng một hàng tự giãn chiều cao theo thẻ có nội dung cao nhất trong hàng đó.
