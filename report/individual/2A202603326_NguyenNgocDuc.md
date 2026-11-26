# Báo cáo Day 14 — Nguyễn Ngọc Đức — 2A202603326

- Mã học viên dùng với `--student`: `2A202603326`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` — tăng từ 0.1 (gốc) lên khoảng 0.4–0.5. `min_points` (5–10) có thể giúp thêm một chút, còn `range_m` gần như không ảnh hưởng.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Tập A thừa box nhiều hơn hẳn sót box. Với ban đầu thì model dự đoán 72 box trong khi tôi giữ lại 39 box sau khi sửa tay. So khớp theo tâm box thì có khoảng 35 box thừa (s02f19: 16, s03f00: 6, s04f47: 13), nhưng chỉ sót 2 box (1 Pedestrian ở s02f19, 1 Truck ở s03f00). Phần lớn box thừa có score thấp (0.1–0.5): riêng s04f47 có 9 box thừa với score ≤ 0.2. Ở s02f19, nhiều box thừa là Cyclist hoặc Car với score khoảng 0.4–0.56. Nên là tăng`score_thr` sẽ bỏ được nhiều box thừa mà gần như không làm mất box đúng. Cả 2 box bị sót đều không phải do ngưỡng score, nên up ngưỡng sẽ không làm số box sót tăng lên.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
