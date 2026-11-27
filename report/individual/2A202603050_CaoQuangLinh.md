# Báo cáo Day 14 — Cao Quang Linh — 2A202603050

- Mã học viên dùng với `--student`: `050`
- `seed_tag` trong `frames_A.txt` và `frames_B.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` từ `0.1` lên khoảng `0.3`.
- Lý do: số đo gốc trên tập A có 39 box cần xóa, so với 6 box cần thêm. Ảnh BEV của `s01f49` cũng cho thấy nhiều box dự đoán dư quanh xe và vật thể ở xa. Tăng ngưỡng tin cậy có thể loại bớt box yếu; cần kiểm tra để tránh làm tăng số vật thể bị bỏ sót.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 39 | 6 | 12 | 23.7 |
| `best_config.json` | 18 | 9 | 10 | 19.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.4`, `min_points: 0 -> 10`.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  - `s01f49: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 11.1 (tốt nhất có thể 10.6)`
  - `s03f04: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.6 (tốt nhất có thể 5.9)`
  - `s05f29: cấu hình chọn {'score_thr': '0.4', 'min_points': '10'} → 2.9 (tốt nhất có thể 1.7)`
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: cấu hình chọn trên leave-one-out dao động giữa `0.5/0` (`s01f49`, `s03f04`) và `0.4/10` (`s05f29`), chênh so với mức tốt nhất có thể (oracle) lần lượt `0.5`, `0.7` và `1.2` điểm nên có rủi ro overfit trên 3 frame. Tuy nhiên vẫn chọn `best_config.json` (`score_thr=0.4`, `min_points=10`) vì đạt tổng chi phí thấp nhất (`19.4`, bằng với `score_thr=0.5`) nhưng giảm số box bỏ sót cần vẽ thêm (`9` so với `13` ở `0.5`).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_050/compare/s01f49.jpg)

- `scripts/pp_compare.py` báo giảm 18% công sửa trên tập A (từ `23.7` xuống `19.4`; từng frame: `s01f49` `12.7 -> 10.6`, `s03f04` `6.0 -> 5.9`, `s05f29` `5.0 -> 2.9`).
- Dự đoán tăng `score_thr` lên khoảng `0.3` **đúng một phần**: so với cấu hình gốc, `score_thr=0.3` giảm số box cần xóa từ 39 xuống 34 và số box cần sửa từ 12 xuống 11, nhưng số box cần thêm tăng từ 6 lên 7; chi phí giảm từ `23.7` xuống `22.7`. Kết hợp `min_points=10` cho kết quả `32` xóa, `7` thêm, `11` sửa, chi phí `22.1`. Cấu hình được chọn cuối cùng (`score_thr=0.4`, `min_points=10`) tốt hơn trên tập A với `18` xóa, `9` thêm, `10` sửa, chi phí `19.4`. Như vậy hướng tăng ngưỡng có ích nhưng `0.3` chưa phải cấu hình tốt nhất; kết quả sweep và leave-one-out cho thấy lựa chọn cần cân bằng box thừa với box bị bỏ sót.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_050/frames_B.txt --config d14_050/best_config.json --gt d14_050/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 68 | 25 | 9 | 49.9 |

| Frame | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| `s01f02` | 5 | 6 | 1 | 8.0 |
| `s01f19` | 2 | 1 | 1 | 2.1 |
| `s01f56` | 5 | 1 | 2 | 3.5 |
| `s02f02` | 4 | 1 | 2 | 3.2 |
| `s02f20` | 4 | 2 | 1 | 3.7 |
| `s02f40` | 14 | 2 | 0 | 6.2 |
| `s04f13` | 4 | 3 | 0 | 4.2 |
| `s04f28` | 3 | 2 | 1 | 3.4 |
| `s04f47` | 1 | 4 | 0 | 4.3 |
| `s05f00` | 8 | 0 | 1 | 2.9 |
| `s05f17` | 8 | 3 | 0 | 5.4 |
| `s05f35` | 10 | 0 | 0 | 3.0 |

- Tập B có 164 box tham chiếu và 207 box dự đoán; 139 box được ghép, 68 box dự đoán cần xóa, 25 box cần thêm và 9 box cần sửa. Xóa là thao tác nhiều nhất theo số lượng (68 box; chi phí 20.4), tiếp theo là thêm (25; chi phí 25.0) và sửa (9; chi phí 4.5). Theo công thức chi phí, thêm đóng góp lớn nhất; tổng chi phí là `49.9`. Số box cần xóa tập trung nhiều ở `s02f40` (14) và `s05f35` (10).

## 5. Giới hạn

- Mô hình được huấn luyện trên KITTI và không có lớp Truck/Bus riêng; quy tắc đổi lớp dựa trên kích thước có thể phân loại sai.
- Tập tune A chỉ có 3 frame, nên cấu hình tốt trên A có thể không tổng quát sang 12 frame B.
- Chi phí `0.3 × xóa + 1.0 × thêm + 0.5 × sửa` là chỉ số quy ước, không phải thời gian thao tác thực tế.
