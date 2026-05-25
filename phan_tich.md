# Phân tích cấu hình Logback đa môi trường

- Môi trường Dev dùng để lập trình và debug nên cần in log trực tiếp 
ra Console, mức DEBUG để xem được nhiều thông tin chi tiết.
- Môi trường Prod dùng khi chạy thật trên server nên chỉ ghi mức INFO trở lên 
để tránh log quá nhiều.
- Prod cần lưu log ra file để khi server restart vẫn còn dữ liệu kiểm tra lỗi.
- Prod cần RollingFileAppender để tự động cắt file khi vượt 10MB và 
chỉ giữ log tối đa 30 ngày, tránh làm đầy ổ cứng server.