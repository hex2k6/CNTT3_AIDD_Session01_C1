# C1. Việc đến hạn hôm nay

1. `const today = now.toISOString().slice(0, 10);` lấy ngày theo UTC thay vì ngày theo giờ máy. Gần nửa đêm, ngày UTC có thể khác ngày địa phương, khiến hàm chọn nhầm việc; cần dùng `todayLocal(now)`.

2. `return tasks.filter(t => t.due === today);` chỉ so sánh ngày hạn và không loại việc đã xong. Vì vậy T5 vẫn xuất hiện vào ngày 07/12 dù đã hoàn thành; cần thêm điều kiện `!t.done`.
