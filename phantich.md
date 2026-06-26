## Phần 1: Phân tích Input/Output

### 1. Input của bài toán

* Danh sách sách:

```python
books = [
    {"id": 1, "title": "Python Basic", "quantity": 12},
    {"id": 2, "title": "FastAPI Beginner", "quantity": 3},
    {"id": 3, "title": "Clean Code", "quantity": 5},
    {"id": 4, "title": "Database Design", "quantity": 0},
    {"id": 5, "title": "Web API Design", "quantity": 20}
]
```

* Request:

  * HTTP Method: **GET**
  * Endpoint: **`/books/low-stock`**

---

### 2. Output mong muốn

Nếu có sách sắp hết hàng:

```json
{
    "message": "Danh sách sách sắp hết hàng",
    "data": [
        {
            "id": 2,
            "title": "FastAPI Beginner",
            "quantity": 3
        },
        {
            "id": 3,
            "title": "Clean Code",
            "quantity": 5
        },
        {
            "id": 4,
            "title": "Database Design",
            "quantity": 0
        }
    ]
}
```

Nếu không có sách sắp hết hàng:

```json
{
    "message": "Không có sách nào sắp hết hàng",
    "data": []
}
```

---

### 3. Điều kiện xác định sách sắp hết hàng

Một quyển sách được xem là sắp hết hàng khi:

* Có trường `quantity`.
* `quantity >= 0`.
* `quantity <= 5`.

Nếu:

* Thiếu trường `quantity` → bỏ qua.
* `quantity < 0` → dữ liệu không hợp lệ, bỏ qua.

---

# Phần 2: Đề xuất các giải pháp

## Giải pháp 1: Sử dụng vòng lặp `for`

Ví dụ:

```python
low_stock_books = []

for book in books:
    if "quantity" not in book:
        continue

    if book["quantity"] < 0:
        continue

    if book["quantity"] <= 5:
        low_stock_books.append(book)
```

### Ưu điểm

* Dễ đọc, dễ hiểu.
* Dễ thêm các điều kiện kiểm tra.
* Phù hợp với người mới học.
* Thuận tiện xử lý các trường hợp ngoại lệ.

### Nhược điểm

* Dài hơn.
* Nhiều dòng lệnh.

---

## Giải pháp 2: Sử dụng List Comprehension

Ví dụ:

```python
low_stock_books = [
    book
    for book in books
    if "quantity" in book
    and book["quantity"] >= 0
    and book["quantity"] <= 5
]
```

### Ưu điểm

* Ngắn gọn.
* Viết nhanh.
* Hiệu quả khi điều kiện đơn giản.

### Nhược điểm

* Khó đọc hơn nếu có nhiều điều kiện.
* Khó mở rộng khi cần xử lý nghiệp vụ phức tạp.

---

# Phần 3: So sánh và lựa chọn giải pháp

| Tiêu chí             | Vòng lặp `for` | List Comprehension |
| -------------------- | -------------- | ------------------ |
| Độ dễ hiểu           | ⭐⭐⭐⭐⭐          | ⭐⭐⭐⭐               |
| Độ ngắn gọn          | ⭐⭐⭐            | ⭐⭐⭐⭐⭐              |
| Dễ xử lý bẫy dữ liệu | ⭐⭐⭐⭐⭐          | ⭐⭐⭐                |
| Dễ bảo trì           | ⭐⭐⭐⭐⭐          | ⭐⭐⭐⭐               |

### Giải pháp được lựa chọn

Chọn **vòng lặp `for`**.

**Lý do:**

* Dễ đọc và dễ hiểu.
* Thuận tiện xử lý các trường hợp đặc biệt như thiếu `quantity` hoặc `quantity` âm.
* Dễ mở rộng khi nghiệp vụ thay đổi.
* Phù hợp với các API có nhiều bước kiểm tra dữ liệu.

---

# Phần 4: Thiết kế các bước xử lý

1. Khởi tạo ứng dụng FastAPI.
2. Khai báo danh sách `books`.
3. Tạo endpoint `GET /books/low-stock`.
4. Khởi tạo danh sách `low_stock_books`.
5. Duyệt từng sách trong `books`.
6. Nếu sách không có trường `quantity` thì bỏ qua.
7. Nếu `quantity < 0` thì bỏ qua.
8. Nếu `quantity <= 5` thì thêm vào danh sách kết quả.
9. Sau khi duyệt xong:

   * Nếu danh sách rỗng thì trả về:

     ```json
     {
         "message": "Không có sách nào sắp hết hàng",
         "data": []
     }
     ```
   * Ngược lại trả về:

     ```json
     {
         "message": "Danh sách sách sắp hết hàng",
         "data": low_stock_books
     }
     ```

---

# Phần 5: Triển khai code

```python
from fastapi import FastAPI

app = FastAPI()

books = [
    {"id": 1, "title": "Python Basic", "quantity": 12},
    {"id": 2, "title": "FastAPI Beginner", "quantity": 3},
    {"id": 3, "title": "Clean Code", "quantity": 5},
    {"id": 4, "title": "Database Design", "quantity": 0},
    {"id": 5, "title": "Web API Design", "quantity": 20}
]


@app.get("/books/low-stock")
def get_low_stock_books():
    low_stock_books = []

    for book in books:
        if "quantity" not in book:
            continue

        if book["quantity"] < 0:
            continue

        if book["quantity"] <= 5:
            low_stock_books.append(book)

    if not low_stock_books:
        return {
            "message": "Không có sách nào sắp hết hàng",
            "data": []
        }

    return {
        "message": "Danh sách sách sắp hết hàng",
        "data": low_stock_books
    }
```

---

## Kết quả mong đợi khi gọi `GET /books/low-stock`

{
    "message": "Danh sách sách sắp hết hàng",
    "data": [
        {
            "id": 2,
            "title": "FastAPI Beginner",
            "quantity": 3
        },
        {
            "id": 3,
            "title": "Clean Code",
            "quantity": 5
        },
        {
            "id": 4,
            "title": "Database Design",
            "quantity": 0
        }
    ]
}
