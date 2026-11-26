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
| `best_config.json` | | | | |

Số đo cấu hình gốc được đối chiếu trực tiếp giữa `pred_A.json` và `ref_A.json`. File dự đoán khớp bản sao prelabel đã lưu trước khi sửa nhãn. Tổng cộng 63 box dự đoán, 38 box tham chiếu và 31 cặp khớp theo bộ đo của lab.

| Frame | Box dự đoán | Box tham chiếu | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| `s02f21` | 30 | 13 | 18 | 1 | 4 | 8.4 |
| `s04f43` | 16 | 8 | 9 | 1 | 4 | 5.7 |
| `s05f45` | 17 | 17 | 5 | 5 | 5 | 9.0 |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603183/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603183/frames_B.txt --config d14_2A202603183/best_config.json --gt d14_2A202603183/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
