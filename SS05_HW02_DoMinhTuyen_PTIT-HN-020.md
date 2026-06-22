# BÀI 2: Tối ưu Prompt

# Bối cảnh

Hệ thống cần gửi thông báo Email và SMS cho khoảng **1 triệu người dùng** khi có chương trình khuyến mãi. Nếu gửi đồng bộ (Synchronous) ngay trong lúc người dùng thao tác thì API sẽ bị chậm hoặc Timeout. Vì vậy cần thiết kế giải pháp xử lý bất đồng bộ (Asynchronous Processing) có khả năng mở rộng và chịu tải cao.

---

# Prompt sau khi tối ưu

```text
Bạn là một Solution Architect và Senior Java Developer có kinh nghiệm thiết kế hệ thống phân tán sử dụng Spring Boot.

Bối cảnh:
Tôi đang xây dựng Notification Service để gửi Email và SMS cho khoảng 1.000.000 người dùng khi có chương trình khuyến mãi. Nếu gửi đồng bộ trong lúc người dùng thao tác thì API sẽ bị Timeout và ảnh hưởng đến trải nghiệm người dùng.

Yêu cầu:

1. Đừng viết code ngay.

2. Hãy đề xuất ít nhất 3 phương án triển khai xử lý bất đồng bộ (Multiple Options), ví dụ:
   - Spring @Async + ThreadPoolTaskExecutor
   - RabbitMQ Message Queue
   - Apache Kafka Event Streaming

3. Lập bảng so sánh (Trade-offs) giữa các phương án theo các tiêu chí:
   - Hiệu năng
   - Khả năng mở rộng
   - Độ phức tạp triển khai
   - Độ tin cậy
   - Khả năng chịu tải
   - Trường hợp sử dụng phù hợp

4. Thực hiện phân tích giả định (What-if Scenario):
   - Nếu hệ thống phải gửi cho 10 triệu người dùng thì sao?
   - Nếu RabbitMQ hoặc Kafka bị gián đoạn thì xử lý như thế nào?
   - Nếu Email Server phản hồi chậm thì hệ thống nên xử lý ra sao?
   - Nếu Consumer bị lỗi trong lúc xử lý thì cơ chế Retry và Dead Letter Queue nên hoạt động như thế nào?

5. Sau khi phân tích, hãy đề xuất phương án phù hợp nhất và giải thích lý do.

6. Cuối cùng mới sinh mã nguồn Java Spring Boot minh họa cho phương án được lựa chọn.
```

---

# Kết quả AI sinh ra

## Bảng so sánh các giải pháp kiến trúc

```text
+----------------------+----------------+----------------+----------------+-------------------------+---------------------------+
| Giải pháp            | Hiệu năng      | Mở rộng        | Độ phức tạp    | Khả năng chịu tải       | Phù hợp                   |
+----------------------+----------------+----------------+----------------+-------------------------+---------------------------+
| Spring @Async        | Trung bình     | Thấp           | Thấp           | Chỉ phù hợp tải vừa     | Dự án nhỏ                 |
| RabbitMQ             | Cao            | Cao            | Trung bình     | Rất tốt                 | Notification Service      |
| Apache Kafka         | Rất cao        | Rất cao        | Cao            | Hàng triệu sự kiện      | Hệ thống phân tán lớn     |
+----------------------+----------------+----------------+----------------+-------------------------+---------------------------+
```

---

## Phương án được lựa chọn

Đối với hệ thống gửi Email và SMS cho khoảng **1 triệu người dùng**, phương án phù hợp nhất là **RabbitMQ**.

### Lý do

* API chỉ cần đưa yêu cầu vào Queue rồi trả kết quả ngay.
* Consumer xử lý gửi Email và SMS ở phía sau.
* Có thể mở rộng nhiều Consumer để tăng tốc độ xử lý.
* Hỗ trợ Retry, Acknowledge và Dead Letter Queue.
* Dễ triển khai hơn Kafka nhưng vẫn đáp ứng tốt yêu cầu chịu tải lớn.

---

## Mã nguồn Java minh họa

```java
@Service
public class NotificationProducer {

    private final RabbitTemplate rabbitTemplate;

    public NotificationProducer(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    public void sendNotification(NotificationMessage message) {
        rabbitTemplate.convertAndSend(
                "notification.exchange",
                "notification.email",
                message
        );
    }
}
```

```java
@Component
public class NotificationConsumer {

    @RabbitListener(queues = "notification.queue")
    public void receive(NotificationMessage message) {
        System.out.println("Sending email to: " + message.getEmail());
        // TODO: Gửi Email hoặc SMS
    }
}
```

---

# Kết luận

Prompt sau khi tối ưu đã tích hợp đầy đủ ba kỹ thuật Prompt Engineering:

* **Multiple Options:** yêu cầu AI đề xuất nhiều phương án thay vì chỉ sử dụng `@Async`.
* **Trade-offs:** yêu cầu AI lập bảng so sánh ưu và nhược điểm của từng kiến trúc.
* **Phân tích giả định (What-if Scenario):** đánh giá các tình huống tải cao, lỗi Queue, Email Server phản hồi chậm và cơ chế Retry.

Nhờ đó, AI không chỉ sinh mã nguồn mà còn hỗ trợ phân tích, lựa chọn kiến trúc phù hợp với hệ thống thực tế có quy mô lớn.
