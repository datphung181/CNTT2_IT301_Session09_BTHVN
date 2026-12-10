# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: PHÙNG DUY ĐẠT  Mã sinh viên: B25DTCN155

Quyết định: **giữ** (đúng ở mọi trường hợp biên, giữ nguyên), **sửa** (giữ cách làm của AI, thêm hoặc thay vài dòng), **loại bỏ** (bỏ cách làm của AI, viết lại).
Bằng chứng: tên test `test_em_` em viết, kết quả của test đó với bản của AI (xanh hay đỏ, dòng thông báo của pytest) và với bản em đã sửa.

| Hàm | Trường hợp biên em thử | Test em viết | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
|---|---|---|---|---|---|---|
| `remove_all` | Xóa nhiều node trùng liên tiếp ở giữa, xóa node ở `tail`, bảng tin rỗng, hoặc xóa hết mọi node | `test_em_remove_all_consecutive_and_tail`, `test_em_remove_all_empty_and_all_match` | Đỏ (`FAILED test_ai_bang_tin.py::test_em_remove_all_consecutive_and_tail - AttributeError: 'NoneType' object has no attribute 'next'` tại dòng 19); `test_em_remove_all_empty_and_all_match` Xanh | **sửa** | Dòng 24 luôn chạy `prev = prev.next` kể cả khi vừa xóa nên bỏ sót node trùng kế tiếp và gây `prev = None` khi xóa `tail`; đồng thời chưa cập nhật `board.tail`. Sửa bằng cách đặt `prev = prev.next` vào nhánh `else:` và thêm `board.tail = prev` sau vòng lặp. | Xanh (cả 2 test đều passed) |
| `count_with_prefix` | Không có phần tử khớp, `prefix` rỗng `""`, `prefix` dài hơn mã thông báo | `test_em_count_with_prefix_edge` | Xanh (`passed`) | **giữ** | Không có lỗi; `str.startswith(prefix)` và duyệt từ `board.head` xử lý đúng mọi trường hợp biên. | Xanh (`passed`) |
| `oldest` | Bảng tin rỗng (`board.tail is None`) và bảng tin có 1 phần tử | `test_em_oldest_empty_and_single` | Đỏ (`FAILED test_ai_bang_tin.py::test_em_oldest_empty_and_single - AttributeError: 'NoneType' object has no attribute 'value'` tại dòng 41) | **sửa** | Dòng 41 truy cập thẳng `board.tail.value` khi `board.tail` là `None`. Sửa bằng cách thêm kiểm tra `if board.tail is None: return None` trước khi trả `board.tail.value`. | Xanh (`passed`) |

Kết quả cuối cùng của `python -m pytest -q test_ai_bang_tin.py`: `8 passed, 1 warning in 0.02s`

Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai? Trả lời trong 1-2 câu:

4 test AI viết chỉ kiểm tra các trường hợp thông thường (xóa phần tử không liền nhau ở đầu/giữa, không kiểm tra `board.tail` và bảng tin rỗng cho `oldest`) nên không kích hoạt lỗi biên. Khi gặp các trường hợp biên như xóa trùng liên tiếp, xóa phần tử cuối hoặc bảng tin rỗng, code của AI mới phát sinh lỗi `AttributeError` và sai con trỏ `tail`.

Nếu em dùng AI trong phần này, ghi lại câu lệnh đã gửi và chỗ em không đồng ý với câu trả lời:

- Câu lệnh: Kiểm tra và đánh giá các trường hợp biên của 3 hàm `remove_all`, `count_with_prefix`, `oldest` trong `ai_bang_tin.py` (AI ban đầu khẳng định: "Đã viết xong ba hàm, chạy test_ai_bang_tin.py đều xanh").
- Chỗ không đồng ý và bằng chứng: Không đồng ý với kết luận code AI đã đúng hoàn toàn dựa trên 4 test xanh; bằng chứng là `test_em_remove_all_consecutive_and_tail` và `test_em_oldest_empty_and_single` đều báo đỏ (`AttributeError`) trên bản gốc của AI trước khi sửa.
