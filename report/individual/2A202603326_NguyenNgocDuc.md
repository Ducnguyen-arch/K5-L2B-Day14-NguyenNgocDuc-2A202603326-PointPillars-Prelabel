# Báo cáo Day 14 — Nguyễn Ngọc Đức — 2A202603326

- Mã học viên dùng với `--student`: `2A202603326`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` — tăng từ 0.1 (gốc) lên khoảng 0.4–0.5. `min_points` (5–10) có thể giúp thêm một chút, còn `range_m` gần như không ảnh hưởng.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Tập A thừa box nhiều hơn hẳn sót box. Với ban đầu thì model dự đoán 72 box trong khi tôi giữ lại 39 box sau khi sửa tay. So khớp theo tâm box thì có khoảng 35 box thừa (s02f19: 16, s03f00: 6, s04f47: 13), nhưng chỉ sót 2 box (1 Pedestrian ở s02f19, 1 Truck ở s03f00). Phần lớn box thừa có score thấp (0.1–0.5): riêng s04f47 có 9 box thừa với score ≤ 0.2. Ở s02f19, nhiều box thừa là Cyclist hoặc Car với score khoảng 0.4–0.56. Nên là tăng`score_thr` sẽ bỏ được nhiều box thừa mà gần như không làm mất box đúng. Cả 2 box bị sót đều không phải do ngưỡng score, nên up ngưỡng sẽ không làm số box sót tăng lên.

## 2. Tập A: sửa tay và tune

`ref_A.json` có 39 box (30 Car, 5 Cyclist, 3 Truck, 1 Pedestrian), còn `pred_A.json` có 72 box. Chi phí = 0.3 × xóa + 1.0 × thêm + 0.5 × sửa, chỉ tính box trong 50 m.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 37 | 4 | 11 | 20.6 |
| `best_config.json` (`score_thr=0.4`, `min_points=5`) | 18 | 6 | 9 | 15.9 |

Chi phí theo từng frame (lấy từ `sweep.csv`):

| Frame | Gốc | `best_config.json` |
|---|---:|---:|
| s02f19 | 9.1 | 7.9 |
| s03f00 | 5.8 | 6.2 |
| s04f47 | 5.7 | 1.8 |
| **Tổng** | **20.6** | **15.9** |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.4; `min_points` 0 → 5. Các tham số còn lại giữ như gốc (`range_m=50`, `nms_thr=0.01`, `max_num=50`, …). Lưới sweep là `score_thr ∈ {0.1, 0.2, 0.3, 0.4, 0.5}` × `min_points ∈ {0, 5, 10}` (15 cấu hình).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s02f19: cấu hình chọn {'score_thr': 0.4, 'min_points': 5} → 7.9 (tốt nhất có thể 7.6)
    s03f00: cấu hình chọn {'score_thr': 0.5, 'min_points': 0} → 6.6 (tốt nhất có thể 5.5)
    s04f47: cấu hình chọn {'score_thr': 0.4, 'min_points': 5} → 1.8 (tốt nhất có thể 1.8)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Chỉ ổn định một phần. Ở 2/3 lần leave-one-out, cấu hình được chọn vẫn là `score_thr=0.4, min_points=5`. Riêng khi bỏ s03f00 ra thì chọn `score_thr=0.5`. Trên frame bị bỏ ra, chi phí cách mức tốt nhất 0.3 (s02f19), 1.1 (s03f00) và 0 (s04f47). Có một frame tệ hơn gốc: s03f00 tăng từ 5.8 lên 6.2. Ở frame này, ngưỡng cao làm mất box đúng nên số box phải thêm tăng lên; frame này tốt nhất ở `score_thr=0.2, min_points=10` (5.5). Tôi vẫn chọn `score_thr=0.4, min_points=5` vì:
  1. Tổng chi phí trên 3 frame thấp nhất (15.9).
  2. Leave-one-out cho thấy `score_thr` luôn được chọn trong khoảng 0.4–0.5, nên xu hướng "tăng ngưỡng" không phụ thuộc vào một frame duy nhất.
  3. `score_thr=0.5` có chi phí gần bằng (16.0) nhưng sót 9 box thay vì 6. Với nhãn tham chiếu, sót box (phải vẽ mới, trọng số 1.0) tốn công hơn thừa box (chỉ cần xóa, trọng số 0.3), nên tôi chọn ngưỡng thấp hơn.

  Chênh lệch 15.9 và 16.0 quá nhỏ để kết luận gì trên 3 frame.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603326/compare/s04f47.jpg)

*s04f47: bên trái là cấu hình gốc (xóa 14, thêm 1, sửa 1 → 5.7); bên phải là `best_config.json` (xóa 1, thêm 1, sửa 1 → 1.8). Đỏ = box thừa, xanh dương = box sót, vàng = cần sửa, xanh lá = đúng.*

- `scripts/pp_compare.py` báo giảm 23% công sửa trên tập A (tổng chi phí 20.6 → 15.9 trên 3 frame). Đây là chi phí tính theo công thức, trên chính 3 frame đã dùng để tune, nên con số này lạc quan, chưa phải số đo trên dữ liệu mới.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Đúng phần lớn, sai một chi tiết.**
  - **Đúng:** `score_thr` là tham số quyết định, và giá trị tốt nhất (0.4) nằm trong khoảng tôi đoán (0.4–0.5). Số box phải xóa giảm từ 37 xuống 18 (−19), chiếm gần hết phần giảm chi phí (19 × 0.3 = 5.7). Rõ nhất là s04f47: số box xóa giảm từ 14 xuống 1, khớp với nhận xét lúc đoán rằng frame này có nhiều box thừa với score ≤ 0.2. `min_points` chỉ giúp thêm một chút, cũng như tôi đoán: ở `score_thr=0.4`, đổi `min_points` từ 0 lên 5 bớt được 1 box phải xóa (16.2 → 15.9), còn `min_points=10` không giúp thêm. Số box cần sửa cũng giảm từ 11 xuống 9, vì một số box lệch có score thấp bị lọc luôn.
  - **Sai:** tôi đoán tăng ngưỡng "sẽ không làm số box sót tăng lên". Thực tế số box phải thêm tăng từ 4 lên 6 ở `score_thr=0.4`, và lên 9 ở `0.5`. Có hai lý do:
    1. Lúc dự đoán tôi so khớp theo tâm box và đếm được 2 box sót. Công cụ chấm lại dùng IoU ≥ 0.3, nên ngay ở cấu hình gốc đã có 4 box sót (2 Cyclist, 1 Pedestrian, 1 Truck).
    2. Một số box đúng có score dưới 0.4 (ở s03f00 và s02f19) bị lọc mất. Vì vậy s03f00 tệ hơn gốc (5.8 → 6.2).

    Tổng chi phí vẫn giảm vì phần bớt được từ 19 box không phải xóa (−5.7) và 2 box không phải sửa (−1.0) lớn hơn phần tăng do 2 box phải thêm mới (+2.0).
  - `range_m` không nằm trong lưới sweep nên tôi chưa kiểm được phần dự đoán về nó.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603326/frames_B.txt --config d14_2A202603326/best_config.json --gt d14_2A202603326/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 82 | 24 | 50 | 73.6 |

`pred_B.json` có 204 box. `ref_B.json` sau khi sửa trên CVAT có 146 box trong 12 frame (119 Car, 10 Pedestrian, 7 Cyclist, 7 Truck, 3 Bus); 122 box khớp được với dự đoán. Chi phí trung bình khoảng 6.1/frame, thấp nhất 2.6 (s01f31), cao nhất 9.9 (s04f01).

| Frame | GT | Pred | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|
| s01f07 | 14 | 17 | 5 | 2 | 2 | 4.5 |
| s01f31 | 6 | 13 | 7 | 0 | 1 | 2.6 |
| s01f58 | 15 | 20 | 7 | 2 | 6 | 7.1 |
| s03f08 | 16 | 20 | 6 | 2 | 7 | 7.3 |
| s03f32 | 4 | 14 | 11 | 1 | 1 | 4.8 |
| s03f57 | 9 | 19 | 12 | 2 | 4 | 7.6 |
| s04f01 | 22 | 20 | 3 | 5 | 8 | 9.9 |
| s04f41 | 9 | 10 | 2 | 1 | 3 | 3.1 |
| s04f59 | 10 | 10 | 3 | 3 | 2 | 4.9 |
| s05f00 | 10 | 19 | 10 | 1 | 4 | 6.0 |
| s05f22 | 12 | 21 | 11 | 2 | 2 | 6.3 |
| s05f43 | 19 | 21 | 5 | 3 | 10 | 9.5 |

- Loại box tốn công sửa nhất ở tập B: **Car**, chủ yếu do phải sửa box. Car chiếm khoảng 40.8/73.6 điểm chi phí:
  - 40 box Car khớp nhưng phải chỉnh vị trí, kích thước hoặc hướng: 40 × 0.5 = 20.0.
  - 46 box Car thừa phải xóa: 13.8.
  - 7 box Car bị sót phải vẽ thêm: 7.0.

  Đứng thứ hai là **Cyclist giả**: model sinh 35 box Cyclist thừa (10.5 điểm), trong khi tập B chỉ có 7 Cyclist thật. Có lẽ cột, biển báo hoặc người đi xe máy bị nhận nhầm thành Cyclist. `score_thr` chung 0.4 không loại được các box này, nên lần sau nên thử đặt ngưỡng riêng `thr_cyc` cao hơn. Truck/Bus thì luôn phải xử lý tay, vì model KITTI không có hai lớp này: 3 Truck và 3 Bus bị sót, 4 Truck bị model gán thành Car phải đổi lớp. Ngoài ra 8 Pedestrian bị sót cũng tốn 8 điểm.

## 5. Giới hạn

- **Chỉ tune trên 3 frame (tập A).** Tôi chọn 1 trong 15 cấu hình dựa trên 39 box tham chiếu. Leave-one-out cho thấy cấu hình được chọn thay đổi khi bỏ s03f00 ra, và trên s03f00 cấu hình tune còn tệ hơn gốc. Con số giảm 23% đo trên chính dữ liệu dùng để tune, nên có thể lạc quan.
- **Không có baseline trên tập B.** Tôi chỉ tạo `pred_B.json` bằng `best_config.json`, chưa chạy cấu hình gốc trên tập B. Vì vậy tôi không biết cấu hình tune giảm được bao nhiêu % công sửa trên dữ liệu mới; chỉ có chi phí tuyệt đối là 73.6 trên 12 frame.
- **Model huấn luyện trên KITTI** chỉ có 3 lớp Car/Pedestrian/Cyclist. Truck/Bus chỉ được suy ra từ kích thước box Car (`truck_l_min`, `bus_l_min`…), nên gần như luôn phải thêm hoặc đổi lớp bằng tay. Dữ liệu VF khác KITTI về cảm biến và bối cảnh giao thông (nhiều xe máy), điều này có thể giải thích một phần số box Cyclist giả.
- **Chi phí là công thức, không phải thời gian sửa thật.** Trọng số 0.3/1.0/0.5 cho xóa/thêm/sửa là giả định. Tôi không đo thời gian thao tác trên CVAT nên không quy đổi được ra giờ công tiết kiệm. Chỉnh yaw hay đổi lớp đều tính 0.5 điểm, dù công sức thực tế khác nhau.
- **Nhãn tham chiếu do một mình tôi sửa**, không có ai review chéo. Nhãn lại được sửa từ pre-label của model, nên có thể bị ảnh hưởng bởi box model đưa ra (anchoring bias). Ngưỡng khớp IoU ≥ 0.3 và dung sai 0.3 m / 10° / 0.2 m cũng ảnh hưởng trực tiếp tới số box xóa/thêm/sửa.
