# Bài 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

## Prompt sau khi tối ưu

```text
Hãy viết một lớp Java có tên VNPayPaymentService để thực hiện xử lý thanh toán qua VNPay.

Yêu cầu:
- Tuyệt đối không hardcode API Key, HASH_SECRET hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn.
- Sử dụng biến môi trường thông qua System.getenv() để lấy khóa bí mật (ví dụ: VNPAY_HASH_SECRET).
- Trước khi sử dụng khóa bí mật, hãy kiểm tra nếu giá trị trả về là null hoặc rỗng thì ném ra IllegalStateException với thông báo rõ ràng.
- Viết mã nguồn theo các thực hành bảo mật tốt, có chú thích ngắn gọn và dễ đọc.
- Chỉ trả về mã nguồn Java hoàn chỉnh.
```

## Đoạn mã nguồn Java do AI sinh

```java
public class VNPayPaymentService {

    private final String hashSecret;

    public VNPayPaymentService() {
        this.hashSecret = System.getenv("VNPAY_HASH_SECRET");

        if (hashSecret == null || hashSecret.trim().isEmpty()) {
            throw new IllegalStateException(
                "Environment variable VNPAY_HASH_SECRET is missing or empty."
            );
        }
    }

    public void processPayment(double amount, String orderId) {
        // TODO: Tạo dữ liệu thanh toán và chữ ký (signature)
        // sử dụng hashSecret để ký dữ liệu gửi đến VNPay.

        System.out.println("Processing payment");
        System.out.println("Order ID: " + orderId);
        System.out.println("Amount: " + amount);

        // Ví dụ:
        // String secureHash = createSignature(paymentData, hashSecret);
        // Gửi request tới VNPay Sandbox.
    }
}
```