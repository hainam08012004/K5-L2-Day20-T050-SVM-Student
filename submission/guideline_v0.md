# Guideline v0 · Nhóm T050 · Road v2.0 · 04/12/2026

> Tối đa một trang. Chỉ gán phần tử đường, **không gán xe, người**. Lớp ngoài bảng dưới: bỏ qua hoàn toàn.

## 1. Lớp cốt lõi (4 lớp) và lý do

| Lớp | Kiểu | Thuộc tính bắt buộc | Vì sao chọn |
|---|---|---|---|
| traffic_light | rectangle | color (đổi theo frame), type | Có trong 10/30 clip của pool (metadata); color là thuộc tính đo kappa/α và flicker |
| traffic_sign | rectangle | group | Có trong 10/30 clip; group đo kappa/α |
| road_curb | polyline | — | Phần tử phổ biến nhất: 11/30 clip, có ở gần như mọi clip đô thị |
| lane | polyline | position, style, color, kind | style và color đo kappa/α; vạch là phần tử chính của SVM |

Không chọn crosswalk, stop_line, road_arrow, road_text, drivable: mỗi lớp chỉ có ở ≤ 2/30 clip nên ít dữ liệu để đo đồng thuận.

## 2. Quy tắc

Khuôn: `[R-<NHÓM>-<số>] Khi <kịch bản>, thì <…> phải <hành vi>, đạt <tiêu chí đo được>.`

**Năm quy tắc video**

1. **[R-TRK-01] ID ổn định:** Khi cùng một vật thể thật xuất hiện liên tục, thì track phải giữ **một ID** suốt clip (kể cả khi to dần, đổi màu hoặc bị che), đạt ID switch = 0.
2. **[R-TRK-02] Khi bị che:** Khi vật thể bị che **một phần** (còn thấy ≥ 50%), thì vẽ phần còn thấy và bật `occluded`. Khi bị che **hoàn toàn ≤ 10 frame** (2 s) rồi hiện lại, thì bật `outside` trong lúc bị che và **dùng lại ID cũ**.
3. **[R-TRK-03] Kết thúc track:** Khi vật thể ra khỏi khung hoặc dưới ngưỡng thấy (box có cạnh ngắn < 10 px; polyline thấy rõ < 50 px), thì đặt `outside` **tại frame đầu tiên** không còn đạt ngưỡng, không để box đứng yên ở frame sau.
4. **[R-TRK-04] Bắt đầu track:** Khi vật thể mới đạt ngưỡng thấy (box có cạnh ngắn ≥ 10 px **và** đọc được loại; polyline ≥ 50 px), thì tạo track **tại frame đó**. Vật bị che hoàn toàn > 10 frame thì coi là track mới.
5. **[R-LIGHT-01] Màu đèn đổi theo thời gian:** Khi đèn đổi màu thật, thì đổi `color` **tại frame đầu tiên** thấy màu mới. Màu mới chỉ kéo dài < 3 frame (lóa, nháy LED) thì giữ màu cũ. Không đọc được màu thì ghi `unknown`. Đạt flicker = 0.

**Quy tắc theo lớp**

- **[R-LIGHT-02]** Chỉ gán đèn **nhìn thấy mặt bóng đèn**. Box sát vỏ đèn, không gồm cột/giá, mép lệch ≤ 3 px. Đèn nhìn từ phía sau hoặc từ bên cạnh: không gán.
- **[R-SIGN-01]** Chỉ gán biển nhìn thấy mặt. Box sát mép biển, không gồm cột. Biển phụ dưới biển chính là box riêng, `group=supplementary`. Không đọc được nhóm thì `group=other`.
- **[R-MARK-01] road_curb:** Polyline chạy theo **đường giao giữa mặt đường và bó vỉa**, từ điểm gần nhất đến điểm xa nhất nhìn rõ, ≥ 4 điểm. Mỗi bên đường là một track riêng.
- **[R-LANE-01] lane:** Polyline theo **tâm vạch sơn**. Vạch đứt: một polyline nối qua các khoảng trống, `style=dashed`. `position`: L1 / R1 = vạch gần nhất bên trái / phải xe mình, L2 / R2 = vạch kế tiếp. Vạch mờ đến mức không thấy rõ ≥ 50 px: không gán.

Nguồn: Road v2.0 (`svmlab/taxonomy.py`) · phiên bản v0.

## 3. Ca chưa rõ (ghi vào edge_cases.csv khi gặp)

- Xe đổi làn khiến vạch L1 thành R1: giữ ID hay tạo track mới? (`position` không đổi được theo frame)
- Vạch đổi từ đứt sang liền giữa clip: một track hay hai track?
- Đèn đếm ngược hoặc đèn mũi tên: chọn `color` hay `type` như thế nào?
- Bó vỉa bị xe đỗ che dài: vẽ nối qua hay cắt thành hai đoạn?
