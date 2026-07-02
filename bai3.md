# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Lý Do Thất Bại Khi "Giao Phó Hoàn Toàn Cho AI Tìm Lỗi" Mà Thiếu Ngữ Cảnh

Cách tiếp cận dùng prompt chung chung `"Tìm lỗi và sửa code giúp tôi"` thất bại trong tình huống này vì những nguyên do sau:

* **AI không tự hiểu được luật kinh doanh (Business Rules):** Đoạn code `if (order.getTotalAmount() > 500000)` là một đoạn code **hoàn toàn đúng về mặt cú pháp (Syntax)** và **hợp lệ về mặt logic lập trình**. AI không thể tự suy luận ra rằng doanh nghiệp của bạn muốn áp dụng mốc `>= 500,000` hay `> 500,000` nếu bạn không cung cấp quy định đó.
* **Sự "lệch pha" về mục tiêu tối ưu:** Khi không có ràng buộc về nghiệp vụ, AI mặc định hiểu "sửa code/tối ưu code" là làm cho mã nguồn ngắn hơn, sạch hơn hoặc chạy nhanh hơn. Do đó, nó sẽ tập trung vào việc biến đổi cấu trúc hiển thị (như chuyển `if-else` thành toán tử ba ngôi `? :`) thay vì đi rà soát từng toán tử so sánh để tìm lỗi logic nghiệp vụ.

---

## 2. Prompt Nâng Cao Cung Cấp Luật Nghiệp Vụ (Business Rule)

Dưới đây là prompt được thiết kế để ép AI phải đối chiếu mã nguồn với quy định kinh doanh, từ đó phát hiện chính xác lỗi ẩn:

```markdown
Đóng vai một Senior Fullstack Developer chịu trách nhiệm Review Code và Refactor cho dự án TechShop.

Nhiệm vụ:
Hãy rà soát đoạn mã nguồn kiểm tra điều kiện Freeship dưới đây, phát hiện lỗi logic nghiệp vụ (Bug nghiệp vụ) và tiến hành tái cấu trúc (Refactor) lại hàm theo chuẩn Clean Code.

Luật nghiệp vụ (Business Rule) bắt buộc của hệ thống:
- "Đơn hàng có tổng giá trị từ 500.000 VNĐ trở lên (>= 500000) sẽ ĐƯỢC miễn phí vận chuyển (Freeship)."

Mã nguồn hiện tại cần kiểm tra:
```java
public boolean checkFreeship(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}

```

Ràng buộc & Định dạng đầu ra:

1. Chỉ ra chính xác dòng code nào đang vi phạm "Luật nghiệp vụ" đã nêu phía trên và giải thích hệ quả thực tế của lỗi đó là gì.
2. Tiến hành Refactor lại hàm: Loại bỏ hoàn toàn cấu trúc `if-else` thừa thãi hoặc toán tử 3 ngôi không cần thiết. Thay vào đó, hãy trả trực tiếp kết quả của biểu thức điều kiện (Return the boolean expression directly) để code đạt độ tối giản và Clean Code cao nhất.
3. Trả về mã nguồn sau khi Refactor trong một code block Java duy nhất.

```

---

## 3. Kết Quả Sau Khi Refactor Của AI (Gemini)

### Phân tích lỗi từ AI:
* **Vị trí lỗi:** Dòng code `if (order.getTotalAmount() > 500000)` đang sử dụng sai toán tử so sánh lớn hơn (`>`).
* **Hệ quả:** Vi phạm trực tiếp luật nghiệp vụ của TechShop. Khi đơn hàng có giá trị chính xác là `500,000` VNĐ, biểu thức `500000 > 500000` sẽ trả về `false`, khiến khách hàng vẫn bị tính phí vận chuyển một cách vô lý và dẫn đến khiếu nại. Toán tử đúng phải là lớn hơn hoặc bằng (`>=`).

### Mã nguồn Java sau khi Refactor (Clean Code):

```java
/**
 * Kiểm tra điều kiện miễn phí vận chuyển (Freeship) của đơn hàng.
 * Theo luật nghiệp vụ: Đơn hàng từ 500.000 VNĐ trở lên (>=) sẽ được freeship.
 *
 * @param order Đối tượng đơn hàng cần kiểm tra
 * @return true nếu đơn hàng đủ điều kiện freeship, ngược lại trả về false
 */
public boolean checkFreeship(Order order) {
    return order != null && order.getTotalAmount() >= 500000;
}

```

*(Lưu ý: AI đã tự động thêm điều kiện phòng vệ `order != null` để tránh lỗi `NullPointerException` - một điểm cộng lớn khi yêu cầu Senior AI review code).*