# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

Lời gọi:

```python
months_to_goal(1000000, 5000000, 800000)
```

| Tầng | balance | Gọi tiếp | Giá trị trả về |
|---|---:|---|---|
| 1 | 1.000.000 | 1.800.000 | `None` |
| 2 | 1.800.000 | 2.600.000 | `None` |
| 3 | 2.600.000 | 3.400.000 | `None` |
| 4 | 3.400.000 | 4.200.000 | `None` |
| 5 | 4.200.000 | 5.000.000 | `None` |
| 6 | 5.000.000 | Không gọi tiếp, điều kiện dừng | `0` |

Tầng có `balance = 5.000.000` trả về `0`. Nhưng ở tầng `balance = 4.200.000`, lời gọi đệ quy không có `return`, nên bản thân tầng này trả về `None`. Giá trị `None` tiếp tục truyền lên các tầng trước.

Lỗi là `TypeError` vì hàm thực hiện phép cộng `None + 1`, mà Python không thể cộng `None` với số nguyên.

Cần viết:

```python
return months_to_goal(balance + monthly, goal, monthly) + 1
```

## 2. Điều kiện balance == goal và cơ sở đúng

Với lời gọi:

```python
months_to_goal(0, 1000000, 300000)
```

Số dư lần lượt là:

```text
0 → 300.000 → 600.000 → 900.000 → 1.200.000
```

Điều kiện `balance == goal` không đúng ở bất kỳ tầng nào vì số dư tăng từ 900.000 lên 1.200.000 và vượt mục tiêu 1.000.000.

Hàm tiếp tục gọi đệ quy nên cuối cùng có thể xảy ra `RecursionError`.

Điều kiện cơ sở cần sửa thành:

```python
if balance >= goal:
    return 0
```

Như vậy, số dư vừa đủ hoặc vượt mục tiêu đều trả về 0 tháng.

## 3. Góp 0đ: kiểm tra cần thêm

Khi `monthly = 0`, số dư không tăng; khi `monthly < 0`, số dư giảm. Nếu chưa đạt mục tiêu, lời gọi đệ quy không tiến đến điều kiện cơ sở.

Cần kiểm tra mức góp dương:

```python
if monthly <= 0:
    return None
```

Kiểm tra này nên đặt sau điều kiện `balance >= goal`, vì nếu số dư đã đạt mục tiêu thì kết quả vẫn phải là 0 tháng.

## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError

Mục tiêu 100.000.000 đồng, số dư ban đầu 0 đồng và góp 50.000 đồng mỗi tháng:

```text
100.000.000 / 50.000 = 2.000 tháng
```

Đệ quy cần khoảng 2.001 tầng gọi, tính cả tầng cơ sở. Sau khi sửa các lỗi logic, chương trình vẫn có thể báo `RecursionError` vì độ sâu đệ quy mặc định của Python chỉ khoảng 1.000 tầng.

## 5. Cách vòng lặp; so sánh bộ nhớ phụ

Có thể dùng vòng lặp `while`: mỗi vòng cộng `monthly` vào `balance`, tăng biến đếm tháng, rồi dừng khi `balance >= goal`.

| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy | O(n), vì có n khung lời gọi trên call stack |
| Vòng lặp | O(1), vì chỉ dùng một số biến cố định |

Vòng lặp có thể xử lý mục tiêu cần hàng chục nghìn tháng mà không tạo hàng chục nghìn khung gọi hàm.

## 6. Vì sao không dùng sys.setrecursionlimit(100000)

Tăng `sys.setrecursionlimit(100000)` không sửa bản chất vấn đề. Đệ quy sâu vẫn tiêu tốn O(n) bộ nhớ call stack và có thể gây tràn stack hoặc làm chương trình không ổn định. Với bài toán này, vòng lặp đơn giản và an toàn hơn.

## 7. Bộ dữ liệu kiểm thử và kết quả mong đợi

| Trường hợp | balance | goal | monthly | Kết quả |
|---|---:|---:|---:|---:|
| Số dư vượt mục tiêu | 6.000.000 | 5.000.000 | 800.000 | 0 tháng |
| Góp vượt ở tháng cuối | 4.500.000 | 5.000.000 | 1.000.000 | 1 tháng |
| Góp 0đ | 1.000.000 | 5.000.000 | 0 | `None` |
| Mục tiêu cần 20.000 tháng | 0 | 20.000 | 1 | 20.000 tháng |
