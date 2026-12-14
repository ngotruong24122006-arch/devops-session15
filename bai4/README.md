# Bài tập 4 - Prometheus File-based Service Discovery

## Cấu trúc
- `prometheus.yml`: cấu hình scrape và đường dẫn file SD.
- `prometheus/targets.json`: danh sách target và label `env=production`.
- `docker-compose.yml`: ví dụ chạy Prometheus độc lập.

## Chạy thử
Từ thư mục này:

```bash
docker compose up -d
docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml
```

Mở `http://localhost:9090/targets` để xem target.

## Kiểm tra tự động phát hiện
Thêm một địa chỉ vào mảng `targets` trong `prometheus/targets.json`, lưu file,
đợi tối đa khoảng 30 giây rồi tải lại trang Targets. Không cần reload/restart
Prometheus khi chỉ thay đổi nội dung file targets.

## Lưu ý
- Hai địa chỉ `10.0.0.51:8080` và `10.0.0.52:8080` là IP ví dụ theo đề.
  Thay bằng địa chỉ backend có thể truy cập được từ container Prometheus.
- Nếu ghép vào project đang có, chỉ thêm mount `./prometheus/targets.json`
  và giữ các service/network/volume hiện có; không ghi đè toàn bộ compose cũ.
- Nếu `prometheus.yml` hiện tại có `global`, `rule_files` hoặc job khác,
  hãy giữ lại và chỉ thay `static_configs` của job microservices bằng
  `file_sd_configs`.
