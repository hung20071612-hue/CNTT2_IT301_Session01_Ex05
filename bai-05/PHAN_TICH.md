# Phân tích lỗi - Bài 5: Lỗi kiểm tra hết hàng trước giờ Flash Sale trên Shopee

## 1. Vì sao gian hàng đủ hàng vẫn báo `SP01` và gây `IndexError` khi rỗng?
- Lỗi do dòng `result = products[0]["code"]`. Khi gian hàng đủ hàng, điều kiện `if` không bao giờ thỏa mãn nên `result` giữ nguyên giá trị ban đầu là `SP01`.
- Khi gian hàng chưa có sản phẩm (`products = []`), truy cập phần tử `products[0]` ngay lập tức gây lỗi `IndexError: list index out of range`.

## 2. Bảng chạy tay trên gian hàng 6 sản phẩm
Ban đầu: `result = "SP01"`, `checked = 0`.

| Lượt | `checked` | `p["code"]` | `p["stock"]` | `result` |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 1 | `SP01` | 12 | `SP01` |
| 2 | 2 | `SP02` | 0 | `SP02` |
| 3 | 3 | `SP03` | 5 | `SP02` |
| 4 | 4 | `SP04` | -2 | `SP02` |
| 5 | 5 | `SP05` | 30 | `SP02` |
| 6 | 6 | `SP06` | 0 | `SP06` |

- Kết quả cuối cùng là `SP06` vì hàm không dừng lại khi gặp `SP02` mà tiếp tục chạy hết danh sách và ghi đè `result` bằng sản phẩm hết hàng cuối cùng.

## 3. Lỗi ở điều kiện `p["stock"] == 0`
- Điều kiện `p["stock"] == 0` bỏ sót trường hợp sản phẩm bị **bán vượt tồn kho** (`stock < 0`, như `SP04` có `stock = -2`).
- Viết lại đúng quy tắc nghiệp vụ: `if p["stock"] <= 0:`.

## 4. Cách sửa để dừng ngay khi gặp và giá trị trả về khi không có
- Khi gặp `p["stock"] <= 0`, dùng ngay `return p["code"], checked` để thoát hàm lập tức.
- Nếu vòng lặp chạy hết danh sách mà không gặp sản phẩm hết hàng nào thì trả về `return None, checked`.

## 5. Trường hợp tốt nhất, xấu nhất và Big-O với gian hàng `n` sản phẩm
- **Trường hợp tốt nhất:** Xét `1` sản phẩm (`O(1)`), khi sản phẩm đầu tiên đã hết hàng.
- **Trường hợp xấu nhất:** Xét `n` sản phẩm (`O(n)`), khi sản phẩm hết hàng nằm ở cuối hoặc toàn bộ gian hàng đều còn hàng.
- Khi nói độ phức tạp của hàm, ta dùng **trường hợp xấu nhất (`O(n)`)** để đảm bảo giới hạn thời gian tối đa trong mọi tình huống.

## 6. So sánh số sản phẩm đã xét với 3.000 gian hàng (mỗi gian hàng 1.000 sản phẩm)
- Mã hiện tại luôn xét đủ `n` sản phẩm với mọi gian hàng.
- Với `3.000` gian hàng × `1.000` sản phẩm, hầu hết hết hàng ngay đầu trang:
  - **Mã hiện tại:** Xét `3.000 * 1.000 = 3.000.000` sản phẩm.
  - **Mã đã sửa:** Mỗi gian hàng dừng ngay ở sản phẩm đầu tiên nên chỉ xét khoảng `3.000 * 1 = 3.000` sản phẩm.