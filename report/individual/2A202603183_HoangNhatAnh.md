# Báo cáo Day 14 — Hoàng Nhật Anh — 2A202603183

- Mã học viên dùng với `--student`: `2A202603183`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr`, dự kiến tăng ngưỡng.
- Vì sao: Tôi dự đoán tăng `score_thr` sẽ loại bỏ bớt box có độ tin cậy thấp.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 32 | 7 | 13 | 23.1 |
| `best_config.json` | 2 | 9 | 11 | 15.1 |

Số đo cấu hình gốc được đối chiếu trực tiếp giữa `pred_A.json` và `ref_A.json`. File dự đoán khớp bản sao prelabel đã lưu trước khi sửa nhãn. Tổng cộng 63 box dự đoán, 38 box tham chiếu và 31 cặp khớp theo bộ đo của lab.

| Frame | Box dự đoán | Box tham chiếu | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| `s02f21` | 30 | 13 | 18 | 1 | 4 | 8.4 |
| `s04f43` | 16 | 8 | 9 | 1 | 4 | 5.7 |
| `s05f45` | 17 | 17 | 5 | 5 | 5 | 9.0 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ `0.1` lên `0.5`; `min_points` giữ ở `0`. Ba mức `min_points=0,5,10` cùng đạt chi phí `15.1` tại `score_thr=0.5`; script lưu tổ hợp đầu tiên là `min_points=0`.
- Kết quả leave-one-out (các dòng `scripts/pp_sweep.py` in ra):

```text
s02f21: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.6 (tốt nhất có thể 3.6)
s04f43: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.0 (tốt nhất có thể 3.0)
s05f45: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 8.5 (tốt nhất có thể 8.1)
```

- Cả ba lượt leave-one-out đều chọn `score_thr=0.5`, `min_points=0`, nên lựa chọn tham số nhất quán trên tập A. Khi chấm frame bỏ ra, `s02f21` và `s04f43` đạt mức chi phí thấp nhất trong lưới; `s05f45` đạt `8.5`, cao hơn mức thấp nhất `8.1` là `0.4`. Cấu hình này không tốt nhất trên mọi frame riêng lẻ, nhưng có tổng chi phí trên A thấp nhất là `15.1`, nên được dùng cho B. Với chỉ 3 frame tune, kết quả này chưa đủ để khẳng định cấu hình sẽ ổn định trên các cảnh khác.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và tuned trên s02f21](../../d14_2A202603183/compare/s02f21.jpg)

- `scripts/pp_compare.py` báo giảm **35%** công sửa trên tập A (làm tròn; tính từ `23.1` xuống `15.1` là khoảng `34.63%`). Đây là chi phí theo công thức của lab, không phải thời gian sửa đo thực tế.
- Tôi đánh giá dự đoán tăng `score_thr` ở mục 1 là **đúng** trên tập A. Số box cần xóa giảm từ `32` xuống `2`, số box cần sửa giảm từ `13` xuống `11`, còn số box cần thêm tăng từ `7` lên `9`. Tổng chi phí giảm từ `23.1` xuống `15.1`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603183/frames_B.txt --config d14_2A202603183/best_config.json --gt d14_2A202603183/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 31 | 37 | 57 | 74.8 |

Đã xuất `ref_B.json` sau khi kiểm tra và sửa đủ 12 frame trên CVAT. File xuất có 162 box; trong phạm vi tâm cách LiDAR tối đa 50 m có 159 box tham chiếu, 153 box dự đoán và 122 cặp khớp theo bộ đo của lab. Cấu hình dùng cho B là `score_thr=0.5`, `min_points=0`.

Ba box ngoài 50 m được giữ nguyên trong bản xuất CVAT và không tham gia số đo bên dưới: hai `Car` tại `s03f21` (khoảng 52.04 m và 50.69 m), một `Bus` tại `s04f32` (khoảng 54.04 m).

| Frame | Box dự đoán trong 50 m | Box tham chiếu trong 50 m | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| `s01f01` | 19 | 21 | 4 | 6 | 5 | 9.7 |
| `s01f17` | 14 | 10 | 4 | 0 | 5 | 3.7 |
| `s01f43` | 12 | 19 | 0 | 7 | 7 | 10.5 |
| `s03f21` | 16 | 26 | 3 | 13 | 5 | 16.4 |
| `s03f42` | 5 | 4 | 1 | 0 | 4 | 2.3 |
| `s03f57` | 10 | 8 | 4 | 2 | 2 | 4.2 |
| `s04f10` | 15 | 16 | 0 | 1 | 7 | 4.5 |
| `s04f32` | 9 | 10 | 1 | 2 | 4 | 4.3 |
| `s04f52` | 9 | 8 | 1 | 0 | 4 | 2.3 |
| `s05f03` | 18 | 14 | 6 | 2 | 7 | 7.3 |
| `s05f21` | 13 | 11 | 6 | 4 | 3 | 7.3 |
| `s05f36` | 13 | 12 | 1 | 0 | 4 | 2.3 |

- Những lỗi tôi thấy tốn công khi sửa B là hộp xe bị lơ lửng hoặc chưa bao đầy đủ vật thể. Ngoài chỉnh lại các hộp xe, tôi còn phải thêm các đối tượng bị bỏ sót thuộc lớp `Pedestrian`, `Cyclist`, `Truck` và `Bus`.

## 5. Giới hạn

- Tập tune A chỉ có 3 frame; kết quả lựa chọn cấu hình chưa đủ để khẳng định hiệu quả trên toàn bộ dữ liệu VF.
- Model được huấn luyện trên KITTI với 3 lớp, không học trực tiếp Truck/Bus. Pipeline suy ra hai lớp này từ kích thước box nên vẫn cần người kiểm tra lại lớp và hình học.
- Chi phí sửa được tính bằng `0.3 × xóa + 1.0 × thêm + 0.5 × sửa`; đây không phải thời gian thao tác đo thực tế và chưa phản ánh đầy đủ độ khó của từng box.
- Bộ đo xác định box cần sửa theo lớp, tâm ngang, kích thước và yaw; không kiểm tra riêng độ lệch tâm theo trục z. Vì vậy, thao tác hạ hộp xe lơ lửng có thể chưa được phản ánh đầy đủ trong số box cần sửa.
- Guideline chưa quy định riêng cách bao hành lý trong trường hợp người kéo vali; trường hợp này cần coach xác nhận.
