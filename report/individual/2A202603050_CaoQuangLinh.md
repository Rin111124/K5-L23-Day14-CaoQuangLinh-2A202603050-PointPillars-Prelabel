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
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

<!-- ![so sánh](../../d14_050/compare/<frame>.jpg) -->

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_050/frames_B.txt --config d14_050/best_config.json --gt d14_050/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Mô hình được huấn luyện trên KITTI và không có lớp Truck/Bus riêng; quy tắc đổi lớp dựa trên kích thước có thể phân loại sai.
- Tập tune A chỉ có 3 frame, nên cấu hình tốt trên A có thể không tổng quát sang 12 frame B.
- Chi phí `0.3 × xóa + 1.0 × thêm + 0.5 × sửa` là chỉ số quy ước, không phải thời gian thao tác thực tế.
