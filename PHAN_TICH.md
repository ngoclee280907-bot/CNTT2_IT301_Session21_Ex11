# Phân tích và thiết kế: kỳ nghỉ k đêm rẻ nhất

## 1. Input / Output

| Hàm | Đầu vào | Kết quả bình thường | Trường hợp biên |
|---|---|---|---|
| `window_totals` | `nightly`: list số nguyên; `k`: số nguyên | List tổng giá từng kỳ nghỉ | `k <= 0` báo `ValueError`; `k > len(nightly)` trả `[]` |
| `cheapest_stay` | `nightly`, `k` | `(ngày nhận phòng, tổng giá)` rẻ nhất | Bằng giá thì lấy ngày sớm hơn; không có kỳ nghỉ trả `None`; `k <= 0` báo lỗi |
| `stays_within` | `nightly`, `k`, `budget`: số nguyên | List ngày nhận phòng có tổng `<= budget` | Không có ngày phù hợp hoặc không đủ đêm trả `[]`; `k <= 0` báo lỗi |
| `stay_report` | `nightly`, `k`, `budget` | Hai dòng báo cáo | Không đủ đêm trả một dòng; `k <= 0` báo lỗi |

## 2. Quy trình bốn bước

1. Tính lại tổng từng kỳ nghỉ bằng cách cộng đủ `k` đêm.
2. Nhận ra hai kỳ nghỉ liền nhau lặp lại phần lớn phép cộng.
3. Dùng cửa sổ trượt: lấy tổng trước, cộng đêm mới và trừ đêm vừa rời cửa sổ.
4. Đối chiếu kết quả với cách tính lại trên nhiều bộ nhỏ.

## 3. Giải thuật window_totals và lưu đồ
B1: Nếu `k <= 0`, báo lỗi.  
B2: Nếu `k` lớn hơn số đêm, trả `[]`.  
B3: Cộng `k` đêm đầu, thêm tổng vào kết quả.  
B4: Mỗi lần trượt, cộng đêm mới, trừ đêm cũ, thêm tổng mới.  
B5: Hết đêm thì trả danh sách tổng.

Lưu đồ dạng chữ: Bắt đầu → kiểm tra `k` → tính cửa sổ đầu → trượt và cập nhật tổng → trả kết quả.

## 4. Chạy tay với k = 3

Tổng cửa sổ đầu, nhận ngày 0, là `800 + 800 + 950 = 2550`.

| i | Thêm `nightly[i]` | Bớt `nightly[i-3]` | Tổng mới | Ngày nhận phòng |
|---:|---:|---:|---:|---:|
| 3 | 1200 | 800 | 2950 | 1 |
| 4 | 1200 | 800 | 3350 | 2 |
| 5 | 800 | 950 | 3200 | 3 |
| 6 | 750 | 1200 | 2750 | 4 |
| 7 | 750 | 1200 | 2300 | 5 |
| 8 | 800 | 800 | 2300 | 6 |

Ngày 5 và ngày 6 cùng có tổng 2300, nên chọn ngày 5 vì đến sớm hơn.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `stay_report(NIGHTLY, 3, 2500)` | Rẻ nhất ngày 5, tổng 2300; vừa ngân sách ngày 5, 6, 7 | Đúng |
| `cheapest_stay([500, 300, 300, 500, 300, 300], 2)` | `(1, 600)` | `(1, 600)` |
| `stay_report(NIGHTLY, 3, 2000)` | Không có ngày vừa ngân sách | Đúng |
| `stay_report(NIGHTLY, 15, 9999)` | `15 đêm: bảng giá chỉ có 14 đêm` | Đúng |
| `window_totals(NIGHTLY, 0)` | Báo `số đêm phải lớn hơn 0` | Đúng |
| `window_totals([], 2)` | `[]` | `[]` |
| 365.000 đêm, `k = 90.000` | Tìm kỳ rẻ nhất dưới 2 giây | Test đạt |

Chạy `python3 -m pytest -q`: **6 passed**.

## 6. Độ phức tạp, số phép cộng
Cách tính lại tốn `O((n-k+1)k)`, tức `O(nk)`. Cửa sổ trượt tốn `O(n)` thời gian; các hàm trả danh sách tổng nên dùng `O(n)` bộ nhớ.

Với `n = 365.000`, `k = 90.000`, cách tính lại cần khoảng `275.001 × 90.000 = 24,75 tỷ` phép cộng. Cửa sổ trượt cần khoảng 90.000 phép cộng ban đầu, rồi 275.000 phép cộng và 275.000 phép trừ khi trượt.