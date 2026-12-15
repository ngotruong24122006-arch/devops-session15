# Bài tập 2: Tối ưu hóa chu kỳ Scrape của Prometheus

## 1. Mục tiêu

Điều chỉnh chu kỳ thu thập metrics và đánh giá rule từ `1s` lên `15s` để giảm số lần Prometheus gọi endpoint metrics, qua đó giảm tải không cần thiết.

## 2. File cấu hình đã sửa

File: `prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'backend-app'
    static_configs:
      - targets: ['backend:8080']
```

Giải thích:

- `scrape_interval: 15s`: Prometheus thu thập metrics từ mỗi target theo chu kỳ 15 giây (trừ khi job có cấu hình riêng ghi đè).
- `evaluation_interval: 15s`: Prometheus đánh giá các recording rule và alerting rule theo chu kỳ 15 giây.
- `job_name`: Tên job giám sát.
- `targets`: Địa chỉ backend mà Prometheus scrape. `backend` phải là hostname/service name có thể phân giải từ mạng Docker của Prometheus.

## 3. Áp dụng cấu hình mới

Đứng tại thư mục chứa `compose.yaml` hoặc `docker-compose.yml`.

### Cách 1: Restart container (không cần bật lifecycle API)

```bash
docker compose restart prometheus
```

Cách này phù hợp khi Prometheus đọc cấu hình từ file được mount vào container lúc khởi động.

### Cách 2: Reload qua HTTP API

Prometheus phải được khởi chạy với tùy chọn `--web.enable-lifecycle`. Nếu chưa bật tùy chọn này, endpoint reload có thể trả về HTTP 404.

Gọi API từ máy host nếu cổng 9090 đã được publish:

```bash
curl -X POST http://localhost:9090/-/reload
```

Hoặc gọi từ một container cùng Docker network, thay `prometheus` bằng tên service nếu khác:

```bash
docker compose exec prometheus wget -qO- --post-data='' http://localhost:9090/-/reload
```

Nếu image không có `wget`, dùng `curl` nếu image có cài công cụ này. Không cần chạy cả hai cách; chỉ cần một cách áp dụng cấu hình thành công.

## 4. Kiểm tra sau khi áp dụng

Kiểm tra container:

```bash
docker compose ps
```

Kiểm tra log Prometheus:

```bash
docker compose logs --tail=100 prometheus
```

Kiểm tra trạng thái target:

1. Mở `http://localhost:9090/targets` (nếu cổng 9090 được publish).
2. Tìm job `backend-app`.
3. Xác nhận target `backend:8080` có trạng thái `UP`.

Có thể kiểm tra giá trị cấu hình đang được Prometheus sử dụng tại `http://localhost:9090/config` nếu endpoint này được truy cập.

Trong Grafana, chọn khoảng thời gian phù hợp và xác nhận biểu đồ tiếp tục có dữ liệu. Với chu kỳ scrape 15 giây, điểm dữ liệu mới thường xuất hiện theo chu kỳ này; thời điểm hiển thị còn phụ thuộc refresh interval của dashboard và thời gian truy vấn.

## 5. Kết quả mong đợi

- `scrape_interval` được đặt thành `15s`.
- `evaluation_interval` được đặt thành `15s`.
- Prometheus tiếp tục scrape được target `backend-app`.
- Dashboard Grafana tiếp tục nhận metrics, với tần suất thu thập mới là 15 giây.

## 6. Lưu ý khi nộp bài

Đưa cả hai file `prometheus.yml` và `README.md` vào thư mục `bai2` trong repository. Nên bổ sung ảnh chụp trang Prometheus Targets thể hiện `backend-app` là `UP` và ảnh cấu hình hoặc log reload thành công làm bằng chứng vận hành.

**Kết luận:** Tăng chu kỳ scrape từ 1 giây lên 15 giây giúp giảm tần suất gọi endpoint metrics. Mức giảm tải thực tế phụ thuộc số lượng target, số metrics và tài nguyên hệ thống.
