# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

top_prices: prices.sort(reverse=True) sửa trực tiếp list gốc. Sửa thành sorted(prices, reverse=True)[:k] (chặn k <= 0 trả về []); bộ nhớ phụ O(n) (hoặc O(k) nếu dùng heapq.nlargest).

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

ranked = prices.sort(reverse=True): list.sort() sửa list tại chỗ và trả về None, nên prices vẫn bị đổi thứ tự còn ranked[:k] gây TypeError.

## 3. Bản sao trong average_price

Bản sao trong average_price: copy = prices[:] tạo bản sao O(n) không cần thiết vì chỉ đọc dữ liệu; bỏ đi và duyệt thẳng prices để đạt O(1).

## 4. ZeroDivisionError và cách sửa

ZeroDivisionError: Xảy ra khi prices rỗng (len == 0). Sửa bằng if not prices: return None.

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

discounted = prices: Không tạo list mới mà chỉ tạo tham chiếu cùng trỏ về prices; lệnh discounted[i] = discounted[i] * (100 - percent) // 100 ghi đè trực tiếp lên prices.

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

cheapest_after_discount O(1) bộ nhớ phụ: Kiểm tra if not prices: return None, rồi dùng generator expression: return min(p * (100 - percent) // 100 for p in prices).

## 7. Bảng độ phức tạp sau khi sửa


| Hàm                        | Thời gian     | Bộ nhớ phụ |
| --------------------------- | -------------- | ------------- |
| `top_prices`                | O(n log n)     | O(n)          |
| `average_price`             | O(n)           | O(1)          |
| `cheapest_after_discount`   | O(n)           | O(1)          |
| --------------------------- | -------------- | ------------  |
