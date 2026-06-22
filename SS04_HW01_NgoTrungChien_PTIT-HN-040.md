# BÀI 1: Phân tích & Lựa chọn Prompt tối ưu hóa mã nguồn

## Đáp án

**Chọn phương án B.**

---

## Vì sao phương án B là tối ưu nhất?

Phương án B chứa đầy đủ 5 thành phần của một Prompt hiệu quả:

| Thành phần   | Nội dung                                                |
| ------------ | ------------------------------------------------------- |
| 👤 Vai trò   | Java Senior Developer                                   |
| 🎯 Mục tiêu  | Refactor nested conditions thành guard clauses          |
| 📚 Ngữ cảnh  | Class DiscountService                                   |
| 📌 Ràng buộc | Giữ nguyên nghiệp vụ, Java 11, không đổi đầu vào/đầu ra |
| 📄 Định dạng | Trả về code Java hoàn chỉnh và giải thích               |

Nhờ có đầy đủ các thành phần trên, AI hiểu chính xác yêu cầu và giảm nguy cơ thay đổi logic nghiệp vụ.

---

## Vì sao không chọn phương án A?

**Prompt A:** "Tái cấu trúc code Java trên để nó đẹp hơn."

### Nhược điểm

- ❌ Không có vai trò cụ thể.
- ❌ Mục tiêu mơ hồ, "đẹp hơn" không có tiêu chuẩn rõ ràng.
- ❌ Không yêu cầu sử dụng guard clauses.
- ❌ Không có ràng buộc giữ nguyên nghiệp vụ.
- ❌ Không quy định định dạng kết quả.

### Rủi ro

AI có thể chỉ đổi tên biến hoặc format code mà không giải quyết vấn đề nested if-else.

---

## Vì sao không chọn phương án C?

**Prompt C:** "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

### Nhược điểm

- ❌ Stream API không phù hợp với bài toán xử lý điều kiện đơn giản.
- ❌ Tập trung vào việc viết ngắn thay vì dễ đọc và dễ bảo trì.
- ❌ Không có ràng buộc bảo toàn nghiệp vụ.
- ❌ Không chỉ định phiên bản Java.

### Rủi ro

Có thể làm thay đổi logic hoặc khiến mã nguồn khó hiểu hơn.

---

## Kết luận

✅ **Phương án B là lựa chọn tốt nhất** vì có đầy đủ:

1. 👤 Vai trò
2. 🎯 Mục tiêu
3. 📚 Ngữ cảnh
4. 📌 Ràng buộc
5. 📄 Định dạng đầu ra

Do đó AI có thể tái cấu trúc mã nguồn theo hướng guard clauses một cách chính xác và an toàn.
