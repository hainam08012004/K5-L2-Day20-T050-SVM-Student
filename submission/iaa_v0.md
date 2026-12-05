# Báo cáo đồng thuận (IAA)

- File: T050_clip_086_p2.xml, T050_clip_086_p3.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## p2 ↔ p3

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

## Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 60 | 2 | 63,3% | -0,214 | [-0,308; -0,133] | không dùng (< 0,667) |
| lane.color | 60 | 2 | 36,7% | -0,451 | [-0,587; -0,337] | không dùng (< 0,667) |
| traffic_sign.group | 0 | 2 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| p2 | 0 | 184 | — |
| p3 | 0 | 104 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

## 3 bất đồng tiêu biểu ở vòng v0

1. **`clip_086 · f5–f49` (`lane.color`, `lane.style`, `position` và ID switch):** `p2` gán `#0 lane` (`f5–f49`) `color=yellow, style=solid, position=L1` và `#1 lane` (`f0–f30`) `color=white, style=dashed, position=R1`; còn `p3` để mặc định `color=white, style=solid, position=L1` cho cả 3 track (`#0 f0–f6`, `#1 f0–f49`, `#2 f16–f49`), đồng thời tách `#0` và `#2` khi bị che `f7–f15` (9 frame ≤ 10 frame) gây 1 ID switch (1,59/100 track-frame), `lane.style` kappa = 0,00 (α = -0,214), `lane.color` kappa = 0,00 (α = -0,451).
2. **`clip_086 · f13–f49` (`road_curb`):** `p2` gán 2 track bó vỉa hai bên (`#2 f0–f49`, `#3 f8–f49`, 92 track-frame); `p3` chỉ gán `#3 road_curb` (`f0–f12`, 13 track-frame) và lệch hình học trung bình 19,6 px, làm F1 `road_curb` đạt 0,06 (TP=3, FP=10, FN=89).
3. **`clip_086 · f34–f49` (`traffic_sign`):** `p2` gán `#4 traffic_sign` (`group=prohibitory`, 16 track-frame) ở vùng xa lề phải; `p3` không gán track `traffic_sign` nào dẫn đến F1 = 0,00 (TP=0, FP=0, FN=16).
