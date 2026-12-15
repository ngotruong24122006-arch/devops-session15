Chạy tại thư mục chứa docker-compose.yml:

Bước 1: Đọc log Grafana
docker compose logs grafana

Theo dõi log liên tục:
docker compose logs -f grafana

Lọc các lỗi thường gặp:
docker compose logs grafana 2>&1 | grep -iE "error|failed|timeout"

Bước 2: Khởi động lại Grafana
docker compose restart grafana

Bước 3: Kiểm tra trạng thái container
docker compose ps

Bước 4: Kiểm tra kết nối Prometheus
docker compose exec grafana wget -qO- http://prometheus:9090/-/ready

Nếu Prometheus phản hồi trạng thái sẵn sàng, kết nối cơ bản đã hoạt động.

Bước 5: Kiểm tra trên giao diện Grafana

1. Truy cập Grafana.
2. Vào Connections → Data sources.
3. Chọn Prometheus.
4. Kiểm tra URL http://prometheus:9090.
5. Nhấn Save & test.
6. Kiểm tra Dashboard.
   Lưu ý: Grafana và Prometheus phải cùng Docker Network, đồng thời prometheus phải đúng tên service trong Docker Compose.
