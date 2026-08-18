# BÀI 1: Phân tích & Lựa chọn - Thiết kế mô tả Tool (Metadata Description) tối ưu

## Phương án lựa chọn: Phương án B

---

## Phân tích phương án chọn (Phương án B)

Phương án B là tối ưu vì:

1. **Mô tả rõ mục đích nghiệp vụ**  
   LLM hiểu được công cụ dùng để làm gì trong ngữ cảnh đặt phòng (kiểm tra phòng trống / tính tổng chi phí), không bị nhầm với tool khác.

2. **Nêu rõ tên và ý nghĩa từng tham số**  
   - `checkInDate`, `checkOutDate` (định dạng yyyy-MM-dd)  
   - `roomType` (Deluxe, Standard…)  
   - `numberOfDays` (phải > 0)  
   Giúp model trích xuất đúng tham số, giảm lỗi thiếu field hoặc sai kiểu dữ liệu.

3. **Chỉ rõ điều kiện sử dụng**  
   Ví dụ: `calculateTotalPrice` chỉ nên gọi sau khi đã biết `roomType` và số ngày thực tế → giảm khả năng gọi tool sai thứ tự.

4. **Phù hợp cơ chế Function Calling của Spring AI**  
   Spring AI chuyển `@Description` / `@Tool(description)` thành phần mô tả trong schema gửi lên LLM.  
   Mô tả càng rõ ràng, có ngữ cảnh nghiệp vụ và ràng buộc tham số → model chọn tool và điền argument càng chính xác.

---

## Phân tích các phương án loại trừ

### Phương án A – Mô tả tối giản

**Nhược điểm / rủi ro:**
- Mô tả quá ngắn, mơ hồ (“Check phòng trống”, “Tính toán giá tiền phòng”).
- Hai tool dễ bị LLM hiểu chồng chéo ý nghĩa → gọi sai tool.
- Không nêu tên tham số và định dạng → model dễ bỏ sót hoặc truyền sai kiểu dữ liệu (ví dụ truyền ngày sai format, hoặc thiếu `numberOfDays`).
- Không có hướng dẫn điều kiện gọi → dễ gọi `calculateTotalPrice` khi chưa có đủ thông tin.

**Kết luận:** Dễ gây nhầm lẫn và lỗi thiếu tham số bắt buộc.

---

### Phương án C – Mô tả kỹ thuật nội bộ

**Nhược điểm / rủi ro:**
- Tập trung vào chi tiết kỹ thuật (class, JPA, bảng MySQL, kiểu dữ liệu Java) thay vì mục đích nghiệp vụ.
- LLM không cần biết “kết nối bảng room_status” hay “nhân đơn giá với số ngày” để quyết định gọi tool.
- Mô tả dài về implementation dễ làm model phân tâm, thậm chí hiểu sai mục đích sử dụng.
- Không giúp model phân biệt rõ khi nào dùng tool nào trong luồng đặt phòng.

**Kết luận:** Không phù hợp với Function Calling – mô tả nên hướng đến “khi nào dùng và dùng như thế nào”, không phải “code chạy ra sao”.

---

## Kết luận

**Chọn Phương án B** vì mô tả vừa đủ chi tiết, tập trung vào nghiệp vụ, nêu rõ tham số và điều kiện sử dụng – giúp LLM phân biệt chính xác hai tool và trích xuất đúng argument khi thực hiện Function Calling trong Spring AI.
