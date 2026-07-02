**Thông tin sinh viên:**
- Họ và tên: Phùng Quang Tiến
- Mã sinh viên: B24DTCN159
- Lớp: CNTT2

---

# BÀI 4: Phân tích & Lựa chọn (Prompt học kiến thức kỹ thuật nâng cao)

**Đáp án lựa chọn:** Phương án B

### 1. Phân tích chi tiết tại sao Phương án B là tối ưu nhất

Phương án B là một thiết kế prompt hoàn hảo cho việc học các khái niệm kỹ thuật trừu tượng, bởi nó áp dụng triệt để các nguyên tắc sư phạm và kỹ thuật Prompting nâng cao:

* **Level-based Explanation (Giải thích đa cấp độ):** Kỹ thuật này yêu cầu AI giải thích bằng phép ẩn dụ (như trạm kiểm soát giao thông) giúp não bộ người học dễ dàng liên kết khái niệm mới với những gì đã biết. Sau khi đã hiểu tư tưởng cốt lõi, người học mới tiếp xúc với các thuật ngữ hàn lâm (Aspect, Pointcut, Advice) ở cấp độ 2, giúp tránh tình trạng bị ngợp kiến thức (Cognitive Overload).
* **Comparative Analysis (Phân tích so sánh):** Bằng cách so sánh AOP với một mô hình quen thuộc là OOP, người học hiểu rõ được giới hạn của OOP (bị lặp code khi xử lý các cross-cutting concerns như logging, bảo mật) và thấy được **lý do tồn tại (Why)** của AOP.
* **Practical Examples (Ví dụ thực tiễn):** Kết hợp lý thuyết ngay lập tức với một đoạn mã nguồn Spring Boot thực tế, có chú thích tiếng Việt rõ ràng, giúp người học chuyển hóa từ "hiểu khái niệm" sang "biết cách áp dụng".

### 2. Phân tích lý do loại trừ các phương án còn lại

**Phương án A:**
* **Nhược điểm:** Quá chung chung và thiếu định hướng.
* **Hệ quả:** AI sẽ trả về một định nghĩa mang tính chất "bách khoa toàn thư", sử dụng ngay các thuật ngữ kỹ thuật khô khan. Người mới bắt đầu đọc vào sẽ rất khó hình dung AOP thực sự hoạt động như thế nào trong luồng ứng dụng.

**Phương án C:**
* **Nhược điểm:** Hoàn toàn bỏ qua mục tiêu "Học hiểu bản chất".
* **Hệ quả:** AI sẽ đóng vai trò như một cỗ máy sinh code (Code Generator) thay vì một người thầy (Tutor). Bạn sẽ có được đoạn code chạy được, nhưng nếu sau này có bug hoặc cần cấu hình AOP phức tạp hơn, bạn sẽ không thể tự giải quyết vì hoàn toàn rỗng kiến thức nền tảng.

### 3. Mã nguồn Java ví dụ Aspect ghi log (Do AI sinh ra từ Phương án B)

Dưới đây là đoạn mã mô phỏng cách cấu hình AOP để ghi log tự động theo yêu cầu của Phương án B:

```java
import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.After;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

/**
 * Lớp Aspect này đóng vai trò như một "Trạm kiểm soát" (Aspect).
 * Nó sẽ tự động can thiệp vào các phương thức mà không cần phải sửa code của phương thức đó.
 */
@Aspect
@Component
@Slf4j
public class LoggingAspect {

    // Pointcut (Trạm thu phí đặt ở đâu?): Định nghĩa nơi Aspect sẽ can thiệp.
    // Ở đây cấu hình: can thiệp vào TẤT CẢ các phương thức (*) 
    // thuộc TẤT CẢ các class trong package 'com.project.service'.
    private final String servicePointcut = "execution(* com.project.service.*.*(..))";

    /**
     * Advice - @Before (Hành động thực hiện TRƯỚC khi phương thức chính chạy)
     * Giống như việc camera ghi hình lúc xe bắt đầu vào trạm thu phí.
     */
    @Before(servicePointcut)
    public void logBeforeMethod(JoinPoint joinPoint) {
        // JoinPoint chứa thông tin về phương thức đang được gọi
        String methodName = joinPoint.getSignature().getName();
        log.info("Bắt đầu thực thi phương thức: {}", methodName);
    }

    /**
     * Advice - @After (Hành động thực hiện SAU khi phương thức chính chạy xong)
     * Giống như việc camera ghi hình lúc xe ra khỏi trạm thu phí.
     */
    @After(servicePointcut)
    public void logAfterMethod(JoinPoint joinPoint) {
        String methodName = joinPoint.getSignature().getName();
        log.info("Đã hoàn thành phương thức: {}", methodName);
    }
}