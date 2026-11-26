# Báo cáo Day 14 — Nguyễn Minh Nam Hải — 2A202603076

- Mã học viên dùng với `--student`: `2A202603076`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` lên ~0,4.
- Vì sao: BEV tập A thừa nhiều hơn sót (gốc: xóa 28, thêm 11, sửa 4, chi phí 21,4). Hộp thừa phần lớn là Car điểm thấp (0,26–0,49) trên bồn cây, hàng rào, xe mình → lọc được. Nhưng 11 vật sót không cứu được, nên chỉ giảm ~1–2 điểm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 28 | 11 | 4 | 21,4 |
| `best_config.json` | 13 | 15 | 3 | 20,4 |

- Tham số đã đổi trong `best_config.json`: `score_thr` → 0,4 (`min_points` giữ 0; sweep `score_thr` 0,1–0,5 × `min_points` 0/5/10).
- Kết quả leave-one-out:

```
s03f12: cấu hình chọn {'score_thr': 0.1, 'min_points': 10} → 9.2 (tốt nhất có thể 6.7)
s04f11: cấu hình chọn {'score_thr': 0.3, 'min_points': 0} → 6.2 (tốt nhất có thể 4.6)
s05f13: cấu hình chọn {'score_thr': 0.4, 'min_points': 0} → 8.2 (tốt nhất có thể 6.8)
```

- Không ổn định: mỗi lần bỏ 1 frame lại chọn cấu hình khác, và s05f13 tệ hơn gốc (6,8 → 8,2). Vẫn chọn 0,4 vì tổng 3 frame thấp nhất, nhưng chỉ lợi 1 điểm (5%), dễ là nhiễu.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603076/compare/s04f11.jpg)

- `scripts/pp_compare.py` báo giảm 5% (21,4 → 20,4).
- Dự đoán đúng: xóa −15 hộp (−4,5) nhưng thêm +4 vật (+4,0) do ngưỡng 0,4 lọc mất cả xe/người thật điểm thấp. s04f11: hộp đỏ trên bồn cây biến mất, 2 xe thật thành sót; s05f13 tăng 6,8 → 8,2.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603076/frames_B.txt --config d14_2A202603076/best_config.json --gt d14_2A202603076/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 101 | 38 | 3 | 69,8 |

- Loại box tốn công sửa nhất ở tập B: vật bị sót (38 × 1,0 = 38 điểm, 54%) — chủ yếu Pedestrian/Cyclist ở vạch qua đường và Bus/Truck/van mà model không có lớp. Kế đến là Car thừa trên bồn cây, hàng rào, xe mình (101 × 0,3 = 30,3).

## 5. Giới hạn

- Chỉ tune trên 3 frame; leave-one-out cho thấy cấu hình không ổn định nên kết quả khó chuyển sang tập B.
- Model KITTI không có Truck/Bus: xe lớn luôn bị sót hoặc gán Car, tune ngưỡng không sửa được.
- Chi phí là công thức (0,3/1,0/0,5, khớp IoU BEV ≥ 0,3), chưa phải thời gian sửa thật; lỗi yaw/đáy lơ lửng có IoU vẫn ≥ 0,3 nên không bị tính.
