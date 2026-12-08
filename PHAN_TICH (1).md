# PHÂN TÍCH LỖI – Playlist (danh sách liên kết đơn có tail)

## 1. Vẽ danh sách sau từng lệnh `add_last` (mã gốc)

**Lệnh 1: `add_last("ZM001")`** – danh sách rỗng nên chạy nhánh `if`: head = tail = node ZM001.

```
head,tail
   |
 ZM001 -> None          size = 1
```

**Lệnh 2: `add_last("ZM002")`** – chạy nhánh `else`: `self.tail.next = node`, nhưng **tail không được dời**.

```
head,tail
   |
 ZM001 -> ZM002 -> None          size = 2
```

Sau lệnh thứ hai, **tail vẫn trỏ tới node ZM001** (đáng lẽ phải là ZM002).

**Lệnh 3: `add_last("ZM003")`** – `self.tail.next = node` với tail vẫn là ZM001 nên ghi đè `ZM001.next`.

```
head,tail
   |
 ZM001 -> ZM003 -> None          size = 3
 
 ZM002 -> None   (node mồ côi, không ai trỏ tới)
```

## 2. Vì sao ZM002 biến mất?

Vì tail vẫn là ZM001 nên lệnh `self.tail.next = node` gán lại `ZM001.next` từ ZM002 sang ZM003. Con trỏ duy nhất trỏ tới ZM002 bị ghi đè, nên **không còn node nào trỏ tới ZM002**. Duyệt từ head không bao giờ tới được ZM002 (Python sẽ thu hồi node này).

## 3. Cần thêm dòng nào, ở nhánh nào?

Thêm `self.tail = node` ở **nhánh `else`**, ngay sau `self.tail.next = node`:

```python
else:
    self.tail.next = node
    self.tail = node   # dời tail sang node mới
```

## 4. Sau `morning.add_first("ZM010")`, head và tail là gì?

`add_first` chỉ gán `self.head = node` nên **head = ZM010, còn tail = None** (không đổi so với lúc rỗng). Danh sách có một node nhưng tail không biết node cuối ở đâu: trạng thái không nhất quán.

## 5. Vì sao `self.tail.next = node` báo AttributeError?

Khi chạy `morning.add_last("ZM011")`, head đã khác None (là ZM010) nên chương trình rẽ vào nhánh `else`. Nhưng tail đang là `None`, nên `self.tail.next` tương đương `None.next` → `AttributeError: 'NoneType' object has no attribute 'next'`.

## 6. `add_first` cần làm thêm gì khi danh sách rỗng?

Khi danh sách rỗng (`self.tail is None`), node mới vừa là đầu vừa là cuối, nên phải gán thêm `self.tail = node`:

```python
if self.tail is None:
    self.tail = node
```

## 7. Vì sao size là 3 mà không phải 4?

`add_last` tăng size ở cả 3 lần gọi (0 → 3), còn **`add_first` quên tăng `size`**, nên lần chèn ZM000 không được tính. Cần thêm `self.size += 1` vào `add_first`.

## 8. Sau khi sửa có còn O(1) không?

**Có.** Cả hai phương thức chỉ thực hiện một số bước cố định: tạo một node, vài phép gán con trỏ (`head`, `tail`, `tail.next`), một phép kiểm tra rỗng và `size += 1`. Không có vòng lặp duyệt danh sách; nhờ giữ sẵn `tail` nên không cần đi từ head đến cuối. Do đó thời gian không phụ thuộc số bài trong danh sách.

## Mã sau khi sửa

```python
def add_first(self, code):
    node = Node(code, self.head)
    self.head = node
    if self.tail is None:
        self.tail = node
    self.size += 1

def add_last(self, code):
    node = Node(code)
    if self.head is None:
        self.head = node
        self.tail = node
    else:
        self.tail.next = node
        self.tail = node
    self.size += 1
```

## Kết quả chạy `python playlist.py`

```
Danh sách phát: ZM000 -> ZM001 -> ZM002 -> ZM003 -> None
Bài cuối danh sách: ZM003
Số bài: 4
Danh sách buổi sáng: ZM010 -> ZM011 -> None
```
