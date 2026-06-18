## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

**1. Prompt mới được thiết kế:**
> "Hàm Java `calculateVAT` dưới đây dùng để tính thuế VAT (10%) nhưng đang gặp lỗi logic nghiệp vụ nghiêm trọng khi giá trị hóa đơn đầu vào là số âm hoặc bằng không (`amount <= 0`). Hãy chỉnh sửa lại đoạn code này để kiểm tra và chặn tính hợp lệ của dữ liệu đầu vào. Nếu `amount <= 0`, hãy ném ra ngoại lệ `IllegalArgumentException` kèm thông báo lỗi rõ ràng.
> ```java
> public class TaxCalculator {
>     public static double calculateVAT(double amount) {
>         return amount * 0.1;
>     }
> }
> ```"

**2. Đoạn code Java đã được AI sửa đổi:**
```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        // Kiểm tra tính hợp lệ của tham số đầu vào (Chặn lỗi logic đầu vào âm hoặc bằng 0)
        if (amount <= 0) {
            throw new IllegalArgumentException("Số tiền hóa đơn đầu vào phải lớn hơn 0.");
        }
        return amount * 0.1;
    }
}