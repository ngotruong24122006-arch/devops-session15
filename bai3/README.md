# Bài tập 3: Xử lý cảnh báo giả (False Alarm)

## 1. Mục tiêu

Điều chỉnh rule `HighCPUUsage` để chỉ cảnh báo khi CPU sử dụng trên 85% liên tục trong 5 phút, hạn chế cảnh báo do spike ngắn.

## 2. File rule đã sửa

File: `alert_rules.yml`

```yaml
groups:
  - name: CPU_Alerts
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100) > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage detected"
          description: "CPU usage on {{ $labels.instance }} has been above 85% for more than 5 minutes."
```

Giải thích:

- `expr`: Tính phần trăm CPU không ở trạng thái idle theo từng instance và so sánh với ngưỡng 85%.
- `for: 5m`: Điều kiện phải đúng liên tục 5 phút thì alert mới chuyển sang trạng thái firing.
- `severity: warning`: Gắn mức độ cảnh báo warning.
- `annotations`: Nội dung mô tả cảnh báo.

## 3. Khai báo rule file trong prometheus.yml

Đảm bảo file `prometheus.yml` có khai báo `rule_files` và đường dẫn bên trong container trỏ đúng vị trí file đã mount:

```yaml
rule_files:
  - /etc/prometheus/alert_rules.yml
```

Ví dụ bind mount trong Docker Compose (điều chỉnh đường dẫn bên trái theo cấu trúc dự án):

```yaml
volumes:
  - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
  - ./alert_rules.yml:/etc/prometheus/alert_rules.yml:ro
```

Nếu dự án đã có `rule_files` hoặc volume mount tương ứng thì không khai báo trùng; chỉ cần đảm bảo đường dẫn khớp nhau.

## 4. Kiểm tra cú pháp bằng promtool

Nếu Prometheus container có sẵn `promtool`, chạy tại thư mục chứa file Compose:

```bash
docker compose exec prometheus promtool check rules /etc/prometheus/alert_rules.yml
```

Kết quả hợp lệ thường có thông báo tương tự:

```text
Checking /etc/prometheus/alert_rules.yml
  SUCCESS: 1 rules found
```

Đường dẫn `/etc/prometheus/alert_rules.yml` phải là đường dẫn thực tế bên trong container. Nếu file được mount ở vị trí khác, thay đường dẫn cho phù hợp.

Có thể kiểm tra file từ máy host nếu đã cài Prometheus:

```bash
promtool check rules alert_rules.yml
```

## 5. Reload cấu hình Prometheus

Nếu Prometheus được bật `--web.enable-lifecycle` và cấu hình đã mount đúng:

```bash
curl -X POST http://localhost:9090/-/reload
```

Hoặc restart service:

```bash
docker compose restart prometheus
```

## 6. Kiểm tra sau khi áp dụng

Kiểm tra log:

```bash
docker compose logs --tail=100 prometheus
```

Mở trang Rules (nếu cổng 9090 được publish):

`http://localhost:9090/rules`

Tìm group `CPU_Alerts` và rule `HighCPUUsage`. Kiểm tra trang Alerts:

`http://localhost:9090/alerts`

Lưu ý: Rule ở trạng thái `inactive` khi điều kiện chưa thỏa là bình thường. Khi CPU vượt 85%, rule cần duy trì điều kiện liên tục đủ 5 phút mới chuyển sang `firing`.

## 7. Kết quả mong đợi

- File rule có ngưỡng `> 85`.
- Thời gian chờ `for: 5m`.
- `promtool check rules` kiểm tra thành công.
- Prometheus load được rule và chỉ kích hoạt cảnh báo khi điều kiện duy trì đủ lâu.

**Kết luận:** Tăng threshold và thời gian `for` giúp giảm cảnh báo do biến động CPU ngắn hạn, đồng thời giữ cảnh báo khi CPU cao kéo dài.
