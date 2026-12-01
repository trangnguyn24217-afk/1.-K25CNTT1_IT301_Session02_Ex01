# 1. Top_price làm đổi thứ tự niêm yết
**Dòng gây lỗi: prices.sort(reverse=True)**
`list.sort()` sắp xếp tại chỗ. Tham số `prices` trở tới chính list của trang gian hàng, nên thứ tự niêm yết bị đổi thành từ đắt đến rẻ

```python
def top_prices(prices, k):
    ranked = sorted(prices, reverse=True)
    return ranked[:k]
```

**Bộ nhớ phụ sau khi sửa là 0(n)**
sorted() tạo một list mới đủ n phân tử, kể cả khi k rất nhỏ. Lát cắt `ranked[:k]`
tạo thêm tôi đa n phần tử, nên tổng vẫn là 0(n).
Mã gốc tốn ít nhất bộ nhứo hơn chủ yế vì sắp xếp ngay trên list gốc, và đó chính là lỗi. (`sort()` vẫn có thể cần bộ nhớ tạm khi sắp xếp)

## 2. Nếu viết `ranked = prices.sort(reverse=True)`

Có hai chuyện xảy ra đối với:
1. `prices` vẫn bịi sắp xếp tại chỗ, tức là thứ tự niêm yết vẫn bị đảo
2. `ranked` nhận giá trị `None`, nên `return ranked[:k]` báo `TypeError`: `NoneType` object is not subsriptable
**Lý do**: `list.sort()` sửa list cũ và trả về None, muốn nhận được một List đã sắp xếp thì dùng `sorted(prices, reverse=True)`

## 3. Bản sao trong `average_price`
Với gian hàng 100.000 sản phẩm, `copy=prices[:]` tạo một list mới có
**100.000 phần tử**. Đây là bản sao nông: list mới chứa 100.000 tham chiếu tới các số nguyên đã có, các số nguyên không bị nhân đôi

**Hàm không cần bản sao này.** Hàm chỉ đọc từng giá trị cộng dồn, không sửa gì, nên duyệt thẳng trên `prices` là đủ 

## 4. Lỗi `ZeroDivisionError` với gian hàng mới
 
Với `prices = []`, vòng lặp không chạy lần nào nên `total = 0`, còn `len(copy) = 0`. Lệnh `return total / len(copy)` trở thành `0 / 0` và báo `ZeroDivisionError`. Hàm gốc không xử lý trường hợp list rỗng, dù chú thích của hàm yêu cầu trả về `None`.
 
**Cách sửa:** kiểm tra list rỗng trước khi chia.
 
```python
def average_price(prices):
    if not prices:
        return None
    total = 0
    for p in prices:
        total += p
    return total / len(prices)
```

## 5. `discounted = prices` trong `cheapest_after_discount`
 
**`discounted` và `prices` không phải hai list khác nhau.** Lệnh gán không tạo bản sao, nó chỉ đặt thêm một tên cho cùng một list. `discounted is prices` cho kết quả `True`.
 
**Lệnh làm giá niêm yết bị giảm** nằm trong vòng lặp:
 
```python
discounted[i] = discounted[i] * (100 - percent) // 100
```
 
Lệnh này ghi giá đã giảm đè lên phần tử thứ i của list dùng chung. Vì vậy giá niêm yết trên trang gian hàng cũng đổi theo. Mỗi lần gọi lại hàm trên cùng list, giá lại bị giảm tiếp trên mức đã giảm.

## 6. Viết lại `cheapest_after_discount` với bộ nhớ phụ O(1)
 
```python
def cheapest_after_discount(prices, percent):
    return min(p * (100 - percent) // 100 for p in prices)
```
 
**Vì sao không cần list giá sau giảm:** kết quả chỉ là một số, là giá nhỏ nhất. `min()` chỉ cần giữ giá nhỏ nhất đã gặp và giá đang xét. Biểu thức trong ngoặc là generator expression: nó tính lần lượt từng giá khi `min()` cần đến, không lưu cả n giá. Do đó hàm không sửa `prices`, không tạo list mới và dùng bộ nhớ phụ O(1).
 
Nếu viết `min([... for p in prices])` (có ngoặc vuông) thì Python tạo list n phần tử, bộ nhớ phụ thành O(n). Cách `discounted = prices[:]` giữ được list gốc nhưng cũng tốn O(n).
 
*Lưu ý:* với list rỗng, `min()` báo `ValueError`, giống mã gốc. Đề bài không quy định kết quả cho trường hợp này ở hàm `cheapest_after_discount`, nên bài làm giữ nguyên cách xử lý. Nếu màn hình "Phân tích giá" gọi cả hàm này cho gian hàng chưa có sản phẩm, nhóm cần quy định giá trị trả về, nếu không màn hình vẫn có thể báo lỗi.