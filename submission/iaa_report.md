# Báo cáo đồng thuận (IAA) · v0 và v1

## IAA v0

- File: T050_clip_086_p2.xml, T050_clip_086_p3.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### p2 ↔ p3

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 60 | 31 | 16 | 0,66 | 0,79 | 0,72 | 7,9 | 0,15 |
| road_curb | polyline | 3 | 10 | 89 | 0,23 | 0,03 | 0,06 | 19,6 | 0,00 |
| traffic_sign | rectangle | 0 | 0 | 16 | 0,00 | 0,00 | 0,00 | — | — |

F1 gộp (micro): **0,44**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 60 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 60 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **1** trên 63 track-frame đã khớp → **1,59 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 60 | 2 | 63,3% | -0,214 | [-0,308; -0,133] | không dùng (< 0,667) |
| lane.color | 60 | 2 | 36,7% | -0,451 | [-0,587; -0,337] | không dùng (< 0,667) |
| traffic_sign.group | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| p2 | 0 | 184 | — |
| p3 | 0 | 104 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `T050_clip_086_p2.xml` · `925b5744477e48eae5d3b071abd10288e518c627ae295fedb9b8bbf7dfe223f8`
- `T050_clip_086_p3.xml` · `664fd7ed0db0b2c10dd152d3ae46de1b40f33ebad32719d19fdf98a7538b7675`

## IAA v1

- File: T050_clip_086_p2.xml, T050_clip_086_p3.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

### p2 ↔ p3

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| lane | polyline | 60 | 31 | 16 | 0,66 | 0,79 | 0,72 | 7,9 | 0,15 |
| road_curb | polyline | 3 | 10 | 89 | 0,23 | 0,03 | 0,06 | 19,6 | 0,00 |
| traffic_sign | rectangle | 0 | 0 | 16 | 0,00 | 0,00 | 0,00 | — | — |

F1 gộp (micro): **0,44**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 60 | 0,00 | cần sửa quy tắc (< 0,6) |
| lane.color | 60 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **1** trên 63 track-frame đã khớp → **1,59 / 100 track-frame**

### Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 60 | 2 | 63,3% | -0,214 | [-0,308; -0,133] | không dùng (< 0,667) |
| lane.color | 60 | 2 | 36,7% | -0,451 | [-0,587; -0,337] | không dùng (< 0,667) |
| traffic_sign.group | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

### Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| p2 | 0 | 184 | — |
| p3 | 0 | 104 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

### Tệp đầu vào (SHA-256)

- `T050_clip_086_p2.xml` · `925b5744477e48eae5d3b071abd10288e518c627ae295fedb9b8bbf7dfe223f8`
- `T050_clip_086_p3.xml` · `664fd7ed0db0b2c10dd152d3ae46de1b40f33ebad32719d19fdf98a7538b7675`

## Phân tích bất đồng

Ba trường hợp bất đồng được đối chiếu từ export thật của p2 và p3. Vì guideline v1 giữ nguyên v0, các kết quả v0 → v1 không thay đổi:

1. **`clip_086 · f5–f49` — lane:** p2 có `#0 lane` `color=yellow, style=solid, position=L1` và `#1 lane` `color=white, style=dashed, position=R1`; p3 có ba track lane `color=white, style=solid, position=L1`, trong đó tách track khi bị che `f7–f15`, dẫn tới 1 ID switch. Kết quả v0 → v1: `lane.style` kappa 0,00, α -0,214; `lane.color` kappa 0,00, α -0,451; không đổi.
2. **`clip_086 · f13–f49` — road_curb:** p2 có hai track bó vỉa hai bên; p3 chỉ có một đoạn ngắn của một track. Kết quả v0 → v1: F1 `road_curb` 0,06, lệch trung bình 19,6 px; không đổi.
3. **`clip_086 · f34–f49` — traffic_sign:** p2 có `#4 traffic_sign`, `group=prohibitory`, trong 16 track-frame; p3 không có track traffic sign. Kết quả v0 → v1: F1 `traffic_sign` 0,00 (TP=0, FP=0, FN=16); không đổi.

Nhóm giữ nguyên nhãn v0 ở vòng v1 vì `CR-T050-01`, `CR-T050-02` và `CR-T050-03` vẫn đang chờ Coach duyệt.

