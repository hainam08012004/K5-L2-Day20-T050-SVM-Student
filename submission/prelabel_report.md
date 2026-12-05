# Báo cáo pre-label

- Model: YOLOE-26s-seg (Nguồn Coach cấp)
- Pre-label: T050_clip_164_model.xml (1 track)
- Đã sửa: T050_clip_164_review.xml (7 track)
- Đã review: 1/1 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 0 (0%) | 1 (100%) | 0 (0%) | 6 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

| Track | Lớp | Frame | Số frame |
|---|---|---|---|
| #4 | road_curb | f0–f14 | 15 |
| #5 | road_curb | f36–f49 | 14 |
| #2 | traffic_light | f0–f12 | 13 |
| #3 | traffic_sign | f34–f46 | 13 |
| #6 | lane | f38–f49 | 12 |
| #1 | traffic_light | f0–f9 | 10 |

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| edit | 0 | 0 | traffic_sign | vòng đời, thuộc tính |

## Ví dụ model bỏ sót (missed)

1. **clip_164 · f0–f9 · Track #1 (`traffic_light`, `color=green`, `type=vehicle`)**: Đèn tín hiệu giao thông treo trên cao phía trước ngã tư hiển thị rõ mặt bóng xanh kèm đồng hồ đếm ngược, nhưng model YOLOE-26s-seg chỉ sinh nhãn cho biển báo ở cột phải và bỏ sót hoàn toàn cụm đèn tín hiệu trên cao.
2. **clip_164 · f34–f46 · Track #3 (`traffic_sign`, `group=prohibitory`)**: Biển cấm đỗ xe (viền đỏ, nền xanh, gạch chéo đỏ) xuất hiện rõ nét bên phải sau khi xe rẽ trái, kích thước lớn (> 60×60 px) nhưng bị model bỏ sót do góc quay thay đổi nhanh khi vào cua.
3. **clip_164 · f0–f14 · Track #4 (`road_curb`)**: Bó vỉa hè bên phải đoạn tiến vào ngã tư kéo dài rõ nét từ mép dưới khung hình lên góc cua; model detection dạng box không phát hiện được các phần tử đường dạng polyline (`road_curb`, `lane`).

