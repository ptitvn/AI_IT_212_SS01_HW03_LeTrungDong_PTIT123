# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

### 1. Prompt mới được thiết kế để khắc phục lỗi biên
> "Hành vi hiện tại của hàm `calculateVAT` đang gặp lỗi logic nghiệp vụ khi cho phép tính thuế trên giá trị hóa đơn âm hoặc bằng 0 (`amount <= 0`). Hãy chỉnh sửa lại đoạn code Java này để kiểm tra tính hợp lệ của dữ liệu đầu vào; nếu giá trị hóa đơn không hợp lệ, hãy ném ra một ngoại lệ (`IllegalArgumentException`) kèm thông báo lỗi rõ ràng."

---

### 2. Đoạn phản hồi và mã nguồn Java đã được AI sửa đổi (Chạy thử nghiệm)

```text
User: Hành vi hiện tại của hàm `calculateVAT` đang gặp lỗi logic nghiệp vụ khi cho phép tính thuế trên giá trị hóa đơn âm hoặc bằng 0 (`amount <= 0`). Hãy chỉnh sửa lại đoạn code Java này để kiểm tra tính hợp lệ của dữ liệu đầu vào; nếu giá trị hóa đơn không hợp lệ, hãy ném ra một ngoại lệ (`IllegalArgumentException`) kèm thông báo lỗi rõ ràng.

public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}

AI: Chào bạn, dưới đây là mã nguồn Java đã được tối ưu hóa để kiểm tra điều kiện biên và chặn hoàn toàn lỗi logic khi số tiền đầu vào nhỏ hơn hoặc bằng 0 theo yêu cầu:

public class TaxCalculator {
    public static double calculateVAT(double amount) {
        // Kiểm tra điều kiện biên: Giá trị hóa đơn phải lớn hơn 0
        if (amount <= 0) {
            throw new IllegalArgumentException("Giá trị hóa đơn (amount) phải lớn hơn 0.");
        }
        
        // Tính toán và trả về thuế VAT (10%) nếu dữ liệu hợp lệ
        return amount * 0.1;
    }
}

Giải thích thay đổi:
- Đã thêm cấu trúc rẽ nhánh `if (amount <= 0)` để lọc và xử lý ngay các dữ liệu không hợp lý ở chặng đầu (fail-fast).
- Sử dụng `IllegalArgumentException` để thông báo tường minh cho các module gọi hàm này biết rằng tham số truyền vào không hợp lệ, ngăn chặn việc phát sinh sai số hoặc lỗi logic dây chuyền trong hệ thống kế toán/bán hàng.