Phần 1: Phân tích logic
1. Tại sao Tên cửa hàng bị null?
   Nguyên nhân: Cơ chế Data Binding của Spring MVC hoạt động dựa trên nguyên tắc khớp tên (Mapping)].

Lỗi cụ thể: * Trong Java Model, thuộc tính đặt tên là name.

Trong HTML, thẻ input lại đặt name="restaurantName".

Hệ quả: Khi submit, Spring tìm trong object RestaurantProfile một hàm setRestaurantName() hoặc thuộc tính restaurantName nhưng không thấy]. Vì "lệch pha" tên gọi nên dữ liệu không đổ vào được, dẫn đến việc name luôn bị null.

2. Tại sao ô Checkbox active không hoạt động đúng?
   Nguyên nhân: Kiểu dữ liệu boolean trong Java chỉ hiểu các giá trị mặc định là true/false (hoặc on/off, 1/0)].

Lỗi cụ thể: Dang để value="MỞ_CỬA" cho thẻ checkbox.

Hệ quả: Khi chủ quán tích chọn, trình duyệt sẽ gửi chuỗi văn bản "MỞ_CỬA" lên Server. Spring "ngơ ngác" không biết phải ép kiểu chuỗi tiếng Việt có dấu đó sang kiểu boolean (đúng/sai) như thế nào]. Kết quả là logic bị sai hoặc văng lỗi ép kiểu ngay lập tức.