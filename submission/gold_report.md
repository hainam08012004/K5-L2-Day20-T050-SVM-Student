# So với team-gold và quyết định

Team-gold: `T050_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| T050_clip_086_p2 | 0,98 | 15,0 | 0 | 0,00 |
| T050_clip_086_p3 | 0,47 | 0,0 | 1 | 1,43 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| T050_clip_086_p2 | lane | 76 | 0 | 7 | 0,96 |
| T050_clip_086_p2 | road_curb | 92 | 0 | 0 | 1,00 |
| T050_clip_086_p2 | traffic_sign | 16 | 0 | 0 | 1,00 |
| T050_clip_086_p3 | lane | 67 | 24 | 16 | 0,77 |
| T050_clip_086_p3 | road_curb | 3 | 10 | 89 | 0,06 |
| T050_clip_086_p3 | traffic_sign | 0 | 0 | 16 | 0,00 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| T050_clip_086_p2 | lane.style | 76 | 1,00 |
| T050_clip_086_p2 | lane.color | 76 | 1,00 |
| T050_clip_086_p2 | traffic_sign.group | 16 | — |
| T050_clip_086_p3 | lane.style | 67 | 0,00 |
| T050_clip_086_p3 | lane.color | 67 | 0,00 |

## Phiếu QC 2

Mẫu kiểm: 63 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 2 (3,2%) · lỗi nhẹ: 3 · ca mơ hồ chờ duyệt: 6

**Quyết định: ⏸ Hold** — lý do: còn 6 ca mơ hồ chưa được duyệt.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 9 | 191 | Đã lấy mẫu |
| clip_152 | 9 | 45 | Đã lấy mẫu |
| clip_164 | 9 | 91 | Đã lấy mẫu |
| clip_198 | 9 | 172 | Đã lấy mẫu |
| clip_308 | 9 | 100 | Đã lấy mẫu |
| clip_349 | 9 | 306 | Đã lấy mẫu |
| clip_354 | 9 | 105 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `T050_clip_086_p2.xml` · `925b5744477e48eae5d3b071abd10288e518c627ae295fedb9b8bbf7dfe223f8`
- `T050_clip_086_p3.xml` · `664fd7ed0db0b2c10dd152d3ae46de1b40f33ebad32719d19fdf98a7538b7675`
- `T050_clip_086_team-gold.xml` · `5e00899e208ba3c86c1c75b20d0f65a92b3a1fc13c82dd761cffe46d93cdb63e`
- `T050_clip_152_p1.xml` · `40876c7b64716d0941f4ad9b34cf163ba157f8360db581c5df31fdacfacdd26c`
- `T050_clip_164_p2.xml` · `804d6cc15a4e9ff3b4b13066684a4e9b7685e7b8d88898db9225caac69fba4a4`
- `T050_clip_198_p2.xml` · `3ff34f54ac1429b9bbd120ac66706e8c1c2537a4b81d13bc20bfd30d40e15698`
- `T050_clip_308_p3.xml` · `1cd2b69d76bb22e4798d11d00c4a4ef780f082f2c7c9935618aeed91ad7a6db1`
- `T050_clip_349_p3.xml` · `014dae83c9c36d3574a453233d0cb4ead5bf84e4e8258f4fb1b1ffd1412880c8`
- `T050_clip_354_p4.xml` · `55b5da5bb1d372944e891929cee3ed0f64239908e17449091f143c5388ab3c49`
- `qc2_sheet.csv` · `5b64e7b5311bea8e3e2e121158f949479eca9b0603b28b4bd29292805319a3b4`
