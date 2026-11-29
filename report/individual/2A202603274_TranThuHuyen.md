# Báo cáo Day 14 — Trần Thu Huyền — 2A202603274

> Báo cáo cá nhân của học viên theo mã và tên ở tiêu đề.

- Mã học viên dùng với `--student`: `2A202603274`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi dự đoán giảm công sửa nhiều nhất: tăng `score_thr` từ 0.1 lên khoảng 0.3–0.4.
- Lý do: ảnh BEV của cả ba frame A cho thấy nhiều box dự đoán dư, nhất là `s05f29`. Trước sweep, đối chiếu nhãn A cho thấy 80 dự đoán so với 51 box tham chiếu; cần xóa 31, thêm 2 và sửa 8. Tôi kỳ vọng tăng ngưỡng sẽ lọc bớt box confidence thấp và giảm số box phải xóa. Rủi ro là bỏ sót vật xa hoặc ít điểm, làm tăng số box phải thêm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 31 | 2 | 8 | 15.3 |
| `best_config.json` | 29 | 3 | 7 | 15.2 |

- Tham số thay đổi: `min_points` từ 0 lên 10; `score_thr` giữ ở 0.1.
- Leave-one-out: bỏ `s01f55`, cấu hình chọn (`score_thr=0.1`, `min_points=10`) có chi phí 4.7, bằng mức tốt nhất có thể 4.7; bỏ `s04f54`, cấu hình chọn (`0.1`, `0`) có chi phí 3.0 so với mức tốt nhất 2.7; bỏ `s05f29`, cấu hình chọn (`0.1`, `10`) có chi phí 7.8 so với mức tốt nhất 6.4.
- Cấu hình tương đối ổn định ở `score_thr=0.1`, nhưng `min_points` thay đổi giữa 0 và 10 khi bỏ từng frame. Mức cải thiện tổng chỉ 0.1 điểm chi phí nên lợi ích nhỏ; kết quả tune trên 3 frame chưa đủ để khẳng định cấu hình tốt hơn trên dữ liệu VF nói chung.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603274/compare/s05f29.jpg)

- `scripts/pp_compare.py` báo giảm khoảng 1% công sửa trên tập A (15.3 xuống 15.2; giảm 0.1 điểm).
- Dự đoán ở mục 1 sai: sweep không tăng `score_thr`; cấu hình tốt nhất giữ 0.1 và tăng `min_points` lên 10. Số box xóa giảm từ 31 xuống 29 và số sửa giảm từ 8 xuống 7, nhưng số thêm tăng từ 2 lên 3. Vì chi phí thêm cao hơn, tổng lợi ích chỉ còn 0.1 điểm.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603274/frames_B.txt --config d14_2A202603274/best_config.json --gt d14_2A202603274/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 278 | 8 | 9 | 95.9 |

- Box Car tốn công sửa nhiều nhất: 154 box xóa, 4 box thêm và 5 box sửa, tương đương 52.7 điểm chi phí; tiếp theo là Cyclist với 33.0 điểm. Các số liệu chỉ tính vật trong phạm vi 50 m.

## 5. Giới hạn

- Sweep chỉ dùng 3 frame tập A nên cấu hình có thể overfit; leave-one-out trên số frame ít chưa đại diện hết các tình huống trong dữ liệu VF.
- Model được huấn luyện trên KITTI, không phải VF; khác biệt miền dữ liệu có thể gây bỏ sót hoặc đặt box sai. KITTI cũng không có lớp Truck/Bus gốc nên việc đổi lớp dựa trên luật kích thước có thể nhầm.
- Chi phí `0.3 × xóa + 1.0 × thêm + 0.5 × sửa` là công thức quy ước của lab, không phải thời gian thao tác thực tế; đánh giá cũng chỉ xét vật trong phạm vi 50 m.
