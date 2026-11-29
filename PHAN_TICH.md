# Phân tích và thiết kế: kiểm tra mã vận đơn trùng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
| --- | --- | --- | --- |
| `has_duplicate_v1(codes)` | codes: list[str] | True / False (bool) | Bẫy 1, 2: True; Bẫy 3: giữ nguyên codes; Bẫy 4: False; Bẫy 5: False (quá 3 giây) |
| `has_duplicate_v2(codes)` | codes: list[str] | True / False (bool) | Bẫy 1, 2: True; Bẫy 3: giữ nguyên codes; Bẫy 4: False; Bẫy 5: False (dưới 3 giây) |
| `print_check_message(codes)` | codes: list[str] | Chuỗi thông báo in hoặc dừng in (str) | Bẫy 1, 2: "Phát hiện mã vận đơn trùng, dừng in."; Bẫy 3: giữ nguyên codes; Bẫy 4: "Chưa có vận đơn để in." / "Không có mã trùng, in 1 vận đơn."; Bẫy 5: "Không có mã trùng, in 100000 vận đơn." (dưới 3 giây) |

## 2. Giải pháp 1

Ý tưởng: Dùng 2 vòng lặp lồng nhau nên là O(n mũ 2), không tốn bộ nhớ phụ nhưng tốn thời gian tra soát nếu có nhiều đơn hàng.

Minh họa trên ví dụ ở mục 1 (["SPX0001", " spx0002", "SPX0003", "SPX0002 "]):
So (0, 1), (0, 2), (0, 3), (1, 2) đều khác; tới (1, 3) chuẩn hóa thành "SPX0002" == "SPX0002" nên trả về True.

Mã giả:

    HÀM has_duplicate_v1(codes):
        VỚI i TỪ 0 ĐẾN len(codes) - 1:
            VỚI j TỪ i + 1 ĐẾN len(codes) - 1:
                NẾU normalize_code(codes[i]) == normalize_code(codes[j]):
                    TRẢ VỀ True
        TRẢ VỀ False

## 3. Giải pháp 2

Ý tưởng: Có tốn bộ nhớ phụ do cần tạo 1 mảng mới đã sắp xếp = sorted rồi dùng nó so sánh tuần tự với với phần tử ở sau.

Minh họa trên ví dụ ở mục 1 (["SPX0001", " spx0002", "SPX0003", "SPX0002 "]):
Chuẩn hóa thành ["SPX0001", "SPX0002", "SPX0003", "SPX0002"], sắp xếp thành ["SPX0001", "SPX0002", "SPX0002", "SPX0003"], so cặp 0-1 khác, so cặp 1-2 thấy "SPX0002" == "SPX0002" nên trả về True.

Mã giả:

    HÀM has_duplicate_v2(codes):
        validate_codes = []
        VỚI MỖI code TRONG codes:
            thêm normalize_code(code) vào validate_codes
        sorted_codes = sorted(validate_codes)
        VỚI i TỪ 0 ĐẾN len(sorted_codes) - 2:
            NẾU sorted_codes[i] == sorted_codes[i + 1]:
                TRẢ VỀ True
        TRẢ VỀ False

## 4. Đo thời gian bằng timeit

| n | Giải pháp 1 (giây) | Giải pháp 2 (giây) |
| --- | --- | --- |
| 1500 | 0.135745 | 0.000209 |
| 3000 | 0.543067 | 0.000371 |
| 6000 | 2.164837 | 0.000746 |

Phiên bản Python và máy đo: Python 3.14.5, Windows-11-10.0.26200-SP0 (Intel64 Family 6 Model 154 Stepping 3, GenuineIntel).

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
| --- | --- | --- |
| Thời gian (Big-O) | O(n mũ 2) | O(n log n) |
| Bộ nhớ phụ (Big-O) | O(1) | O(n) |
| Kết quả đo | 2.164837 giây ở n = 6000 | 0.000746 giây ở n = 6000 |
| Dễ đọc, dễ bảo trì | Ngắn gọn, dễ hiểu | Rõ ràng theo 3 bước, dễ bảo trì |
| Phù hợp với bối cảnh | Không kịp 3 giây với 100.000 đơn | Đạt dưới 3 giây với 100.000 đơn, giữ nguyên list gốc |

Giải pháp được chọn và lý do: 2 do có thể xử lý nhanh trong vòng 3 giây; dựa theo bảng so sánh, O(n log n)

## 6. Chạy tay

Dữ liệu Bẫy 2: ["SPX0009", "SPX0001", "SPX0002", "SPX0009"]

| Bước | Giải pháp 1 | Giải pháp 2 |
| --- | --- | --- |
| 1 | i=0, j=1: "SPX0009" != "SPX0001" | Chuẩn hóa và sorted thành ["SPX0001", "SPX0002", "SPX0009", "SPX0009"] |
| 2 | i=0, j=2: "SPX0009" != "SPX0002" | i=0: "SPX0001" != "SPX0002" |
| 3 | i=0, j=3: "SPX0009" == "SPX0009" -> True | i=1: "SPX0002" != "SPX0009" |
| 4 | - | i=2: "SPX0009" == "SPX0009" -> True |

Số lần so sánh hai mã: giải pháp 1 thực hiện 3 lần, giải pháp 2 thực hiện 3 lần ở vòng lặp kề nhau (chưa tính các phép so sánh trong sorted).