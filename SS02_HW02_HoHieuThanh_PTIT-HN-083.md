1. Prompt sau khi tối ưu

Hãy viết một lớp Java tên VNPayPaymentService dùng để xử lý thanh toán trực tuyến với VNPay. Yêu cầu bảo mật bắt buộc: tuyệt đối không hardcode API Key, Secret Key hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn. Hãy sử dụng System.getenv() để đọc khóa bí mật từ biến môi trường có tên VNPAY_HASH_SECRET.

Ngoài ra, hãy bổ sung logic kiểm tra tính hợp lệ của biến môi trường. Nếu giá trị trả về là null hoặc chuỗi rỗng thì phải ném ra IllegalStateException với thông báo rõ ràng để ngăn hệ thống khởi chạy hoặc xử lý giao dịch trong trạng thái cấu hình không an toàn. Trả về mã nguồn Java hoàn chỉnh kèm chú thích ngắn gọn cho từng phần quan trọng.

2. Mã nguồn Java an toàn do AI sinh ra
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.util.HashMap;
import java.util.Map;

public class VNPayPaymentService {

    private static final String VNP_URL =
            "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";

    private final String hashSecret;

    public VNPayPaymentService() {
        this.hashSecret = loadHashSecret();
    }

    /**
     * Đọc khóa bí mật từ biến môi trường.
     * Không hardcode thông tin nhạy cảm trong mã nguồn.
     */
    private String loadHashSecret() {

        String secret = System.getenv("VNPAY_HASH_SECRET");

        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException(
                    "Biến môi trường VNPAY_HASH_SECRET chưa được cấu hình hoặc đang rỗng."
            );
        }

        return secret;
    }

    /**
     * Tạo URL thanh toán VNPay.
     * Ví dụ minh họa cấu trúc xử lý giao dịch.
     */
    public String createPaymentUrl(
            String txnRef,
            long amount,
            String orderInfo
    ) {

        Map<String, String> params = new HashMap<>();

        params.put("vnp_TxnRef", txnRef);
        params.put("vnp_Amount", String.valueOf(amount));
        params.put("vnp_OrderInfo", orderInfo);

        StringBuilder query = new StringBuilder();

        for (Map.Entry<String, String> entry : params.entrySet()) {

            if (query.length() > 0) {
                query.append("&");
            }

            query.append(
                    URLEncoder.encode(
                            entry.getKey(),
                            StandardCharsets.UTF_8
                    )
            );

            query.append("=");

            query.append(
                    URLEncoder.encode(
                            entry.getValue(),
                            StandardCharsets.UTF_8
                    )
            );
        }

        /*
         * Trong hệ thống thực tế:
         * - Dùng hashSecret để tạo chữ ký HMAC SHA512.
         * - Gắn chữ ký vào request gửi VNPay.
         * - Không ghi log giá trị hashSecret.
         */
        String secureHash = generateSignature(query.toString());

        return VNP_URL
                + "?"
                + query
                + "&vnp_SecureHash="
                + secureHash;
    }

    /**
     * Hàm minh họa sinh chữ ký.
     * Thực tế nên triển khai HMAC SHA512 theo tài liệu VNPay.
     */
    private String generateSignature(String data) {

        return Integer.toHexString(
                (data + hashSecret).hashCode()
        );
    }
}
Giải thích bảo mật
❌ Không hardcode HASH_SECRET trong mã nguồn.
✅ Sử dụng System.getenv("VNPAY_HASH_SECRET") để đọc khóa bí mật từ môi trường vận hành.
✅ Kiểm tra trường hợp biến môi trường bị thiếu hoặc rỗng.
✅ Ném IllegalStateException để ngăn ứng dụng chạy với cấu hình không an toàn.
✅ Giảm nguy cơ lộ API Key khi chia sẻ source code lên GitHub hoặc gửi mã nguồn cho AI/công cụ bên thứ ba.