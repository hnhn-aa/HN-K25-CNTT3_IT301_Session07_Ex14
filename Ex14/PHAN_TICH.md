
# Phân tích và thiết kế: chế độ Phát ngược Zing MP3

## 1. Input / Output

| Hàm                       | Đầu vào (kiểu dữ liệu) | Giá trị trả về                                                                       | Trạng thái danh sách gốc và các bẫy                                                                                                                                                                                                                                                                                                                                 |
| :------------------------- | :--------------------------- | :--------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| reversed_copy(playlist)    | playlist: Playlist           | Một đối tượng Playlist mới có thứ tự ngược lại, với head, tail, size đúng | Danh sách gốc giữ nguyên toàn bộ node và thứ tự cũ. Hai danh sách độc lập hoàn toàn (Bẫy 1: thêm bài vào bản đảo hay bản gốc đều không ảnh hưởng bản kia). Bẫy 4: Nếu playlist rỗng thì trả về Playlist rỗng (head và tail là None, size = 0); nếu có 1 bài thì trả về Playlist mới chứa 1 node mới có cùng giá trị. |
| reverse_in_place(playlist) | playlist: Playlist           | None                                                                                     | Danh sách gốc bị đảo ngược trực tiếp trên các node cũ, không tạo node mới (Bẫy 2), head và tail đổi chỗ cho nhau (Bẫy 3: tail mới trỏ tới None), giữ nguyên phần còn lại nhờ biến lưu node kế tiếp (Bẫy 5). Bẫy 4: Nếu danh sách rỗng hoặc có 1 bài thì giữ nguyên trạng thái, không báo lỗi.                            |

## 2. Đề xuất các giải pháp đảo thứ tự danh sách liên kết đơn

### Giải pháp 1: Tạo danh sách mới bằng cách chèn vào đầu (Head Insertion)

Ý tưởng: Khởi tạo một Playlist mới rỗng. Duyệt tuần tự danh sách gốc từ đầu đến cuối; mỗi bước tạo một node mới mang cùng giá trị và nối vào ngay trước head của danh sách mới (node đầu tiên được thêm chính là tail của danh sách mới).

Minh họa (ZM001 -> ZM002 -> ZM003 -> ZM004 -> None):

* Bước 1 (đọc ZM001): ZM001 -> None (head = ZM001, tail = ZM001)
* Bước 2 (đọc ZM002): ZM002 -> ZM001 -> None (head = ZM002, tail = ZM001)
* Bước 3 (đọc ZM003): ZM003 -> ZM002 -> ZM001 -> None (head = ZM003, tail = ZM001)
* Bước 4 (đọc ZM004): ZM004 -> ZM003 -> ZM002 -> ZM001 -> None (head = ZM004, tail = ZM001)

Mã giả:

Khởi tạo new_playlist = Playlist(), curr = playlist.head

Lặp trong khi curr khác None:

    Tạo new_node = Node(curr.value)

    Nếu new_playlist.head là None thì gán head và tail bằng new_node

    Ngược lại thì gán new_node.next = new_playlist.head và new_playlist.head = new_node

    Tăng new_playlist.size lên 1, dời curr = curr.next

Trả về new_playlist

### Giải pháp 2: Đảo chiều liên kết tại chỗ bằng ba con trỏ (In-place Three-Pointer)

Ý tưởng: Duyệt danh sách gốc một lần bằng ba biến con trỏ prev (khởi tạo None), curr (khởi tạo head) và next_node (lưu node kế tiếp để không mất dấu). Mỗi bước đổi chiều curr.next quay về prev rồi tịnh tiến cả prev và curr lên một bước; cuối cùng cập nhật lại tail và head.

Minh họa (ZM001 -> ZM002 -> ZM003 -> ZM004 -> None):

* Ban đầu: prev = None, curr = ZM001 -> ZM002 -> ZM003 -> ZM004 -> None
* Vòng 1: None <- ZM001 | ZM002 -> ZM003 -> ZM004 -> None (prev = ZM001, curr = ZM002)
* Vòng 2: None <- ZM001 <- ZM002 | ZM003 -> ZM004 -> None (prev = ZM002, curr = ZM003)
* Vòng 3: None <- ZM001 <- ZM002 <- ZM003 | ZM004 -> None (prev = ZM003, curr = ZM004)
* Vòng 4: None <- ZM001 <- ZM002 <- ZM003 <- ZM004 | None (prev = ZM004, curr = None)
* Kết thúc: tail = ZM001, head = ZM004. Kết quả: ZM004 -> ZM003 -> ZM002 -> ZM001 -> None.

Mã giả:

Nếu playlist.head là None hoặc playlist.head.next là None thì kết thúc hàm

Lưu old_head = playlist.head, khởi tạo prev = None, curr = playlist.head

Lặp trong khi curr khác None:

    Lưu next_node = curr.next

    Đổi chiều liên kết: curr.next = prev

    Dời prev = curr, curr = next_node

Gán playlist.tail = old_head và playlist.head = prev

### Giải pháp 3: Đảo chiều bằng ngăn xếp (Stack)

Ý tưởng: Duyệt danh sách gốc từ đầu đến cuối để đẩy toàn bộ phần tử vào một ngăn xếp (LIFO), sau đó lấy từng phần tử ra để nối thành danh sách ngược. (Bị loại vì vi phạm ràng buộc không dùng list/cấu trúc phụ lưu trữ toàn bộ bài hát).

## 3. So sánh các giải pháp

| Tiêu chí                       | Giải pháp 1: Chèn vào đầu tạo bản mới                         | Giải pháp 2: Đảo tại chỗ bằng 3 con trỏ                                                       | Giải pháp 3: Dùng ngăn xếp (Stack)                |
| :------------------------------- | :--------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------- | :----------------------------------------------------- |
| Thời gian (Big-O)               | O(n)                                                                   | O(n)                                                                                                  | O(n)                                                   |
| Bộ nhớ dùng thêm (Big-O)     | O(n)                                                                   | O(1)                                                                                                  | O(n)                                                   |
| Giữ nguyên danh sách gốc     | Có (tạo bộ node độc lập hoàn toàn)                             | Không (đổi liên kết trực tiếp trên danh sách gốc)                                           | Tùy cách cài đặt                                  |
| Độ dễ đọc và dễ bảo trì | Rất cao, thao tác chèn đầu đơn giản, ít rủi ro               | Trung bình khá, cần quản lý chặt thứ tự 3 con trỏ và tail                                   | Trung bình, tốn thêm thao tác quản lý ngăn xếp |
| Mức phù hợp với bối cảnh   | Phù hợp cho nút Xem trước vì giữ nguyên danh sách đang phát | Phù hợp cho nút Áp dụng vì chạy trên điện thoại với 10.000 bài mà không tốn thêm RAM | Không phù hợp vì vi phạm ràng buộc bài toán   |

## 4. Lựa chọn giải pháp cho từng nút và ước lượng tài nguyên

* Nút "Xem trước" (reversed_copy): Chọn Giải pháp 1. Lý do: Bắt buộc giữ nguyên danh sách gốc và tạo bộ node độc lập để hai danh sách không dính vào nhau khi thêm bài mới, chỉ tốn một lần duyệt O(n).
* Nút "Áp dụng" (reverse_in_place): Chọn Giải pháp 2. Lý do: Chạy trực tiếp trên điện thoại với danh sách lên tới 10.000 bài, Giải pháp 2 chỉ tốn O(1) bộ nhớ phụ, không tạo node mới và giữ nguyên danh tính các node cũ.
* Ước lượng số node tạo thêm với danh sách 10.000 bài:
  * Giải pháp 1 (reversed_copy): 10.000 node mới.
  * Giải pháp 2 (reverse_in_place): 0 node mới.

## 5. Bảng chạy tay giải pháp đảo tại chỗ (ZM001 -> ZM002 -> ZM003 -> None)

Khởi tạo: old_head = ZM001, prev = None, curr = ZM001, head = ZM001, tail = ZM003

| Vòng lặp | next_node | curr.next (sau đổi chiều) | prev (cuối vòng) | curr (cuối vòng) | Trạng thái liên kết                |
| :--------- | :-------- | :--------------------------- | :----------------- | :----------------- | :------------------------------------- |
| Vòng 1    | ZM002     | None (ZM001 -> None)         | ZM001              | ZM002              | None <- ZM001   ZM002 -> ZM003 -> None |
| Vòng 2    | ZM003     | ZM001 (ZM002 -> ZM001)       | ZM002              | ZM003              | None <- ZM001 <- ZM002   ZM003 -> None |
| Vòng 3    | None      | ZM002 (ZM003 -> ZM002)       | ZM003              | None               | None <- ZM001 <- ZM002 <- ZM003        |

Kết thúc vòng lặp (curr == None): Gán playlist.tail = old_head (ZM001) và playlist.head = prev (ZM003). Kết quả: ZM003 -> ZM002 -> ZM001 -> None.
