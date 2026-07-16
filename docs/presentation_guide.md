# Tài Liệu Chuẩn Bị Báo Cáo Kỹ Thuật — TicketBox Platform

Tài liệu này hệ thống hóa toàn bộ các khái niệm kiến trúc phần mềm, nguyên lý thiết kế, cơ chế chịu tải cao, và phục hồi (resilience) được áp dụng trong dự án **TicketBox** nhằm phục vụ cho buổi thuyết trình và phản biện đồ án.

---

## Mô Hình Hóa Thiết Kế (Design Modeling)

### Sơ đồ kiến trúc tổng thể (Overall System Architecture)

Dưới đây là sơ đồ mô tả cấu trúc phân tầng và sự tương tác giữa các thành phần của hệ thống TicketBox từ Client, qua Proxy điều phối, đến các module lõi trong Monolith và tích hợp ngoại vi:

```mermaid
graph TB
    classDef client fill:#3b82f6,stroke:#fff,stroke-width:2px,color:#fff;
    classDef proxy fill:#10b981,stroke:#fff,stroke-width:2px,color:#fff;
    classDef backend fill:#8b5cf6,stroke:#fff,stroke-width:2px,color:#fff;
    classDef db fill:#f97316,stroke:#fff,stroke-width:2px,color:#fff;
    classDef ext fill:#6b7280,stroke:#fff,stroke-width:2px,color:#fff;

    %% Client Layer
    subgraph Clients ["Tầng Client"]
        Web["Web App (Next.js)<br/>Khán giả & Admin"]:::client
        Mobile["Mobile App (React Native)<br/>SQLite Local-first (Soát vé)"]:::client
    end

    %% Proxy Layer
    Nginx["Nginx Reverse Proxy & Load Balancer<br/>(Cổng vào 8088 / SSL)"]:::proxy

    %% Backend Monolith Layer
    subgraph Monolith ["Spring Boot Modular Monolith (API Server 8080)"]
        direction TB
        Auth["Module Auth & RBAC"]:::backend
        QueueMod["Module Waiting Room"]:::backend
        Purch["Module Purchase & Idempotency"]:::backend
        Pay["Module Payment Callback"]:::backend
        Check["Module Check-in & Sync"]:::backend
        Bio["Module AI Bio (Apache PDFBox)"]:::backend
        CSV["Module CSV Guest Import"]:::backend
        Notif["Module Transactional Outbox"]:::backend
    end

    %% Database & Cache Layer
    subgraph DataStore ["Tầng Dữ Liệu & Cache"]
        Redis[("Redis Cache & Queue Store<br/>(Cache, Rate-limit, Waiting Queue, Pub/Sub)")]:::db
        Postgres[("PostgreSQL 16 Database<br/>(Concerts, Orders, Tickets, Outbox, Logs)")]:::db
    end

    %% External Layer
    subgraph External ["Dịch Vụ Ngoại Vi"]
        VNPAY["VNPAY / MoMo Sandbox"]:::ext
        NVIDIA["NVIDIA Llama API (AI Bio)"]:::ext
        SMTP["SMTP Mail Server"]:::ext
    end

    %% Connections
    Web -->|HTTPS| Nginx
    Mobile -->|HTTPS / Sync batch| Nginx
    Nginx -->|Định tuyến /api/**| Auth

    %% Monolith internal paths to datastore
    Monolith -->|Đọc/Ghi nhanh| Redis
    Monolith -->|Giao dịch ACID| Postgres

    %% Monolith external paths
    Pay -->|REST API Call| VNPAY
    Bio -->|REST / Async| NVIDIA
    Notif -->|SMTP Protocol| SMTP

    %% Offline flow
    Mobile -.->|Xác thực chữ ký số offline| Mobile
```

### Ánh xạ Module Kiến trúc vào cấu trúc thư mục Mã nguồn (Code Mapping)

Để chuẩn bị cho buổi báo cáo chi tiết về mã nguồn, bảng dưới đây ánh xạ từng thành phần/module trong sơ đồ kiến trúc tổng thể đến thư mục/tập tin code tương ứng trong hệ thống:

| Thành phần trong sơ đồ | Thư mục / Package mã nguồn | Các file chính & Vai trò |
| :--- | :--- | :--- |
| **Tầng Web Client** | [`ticketbox-web/`](ticketbox-web) | Giao diện khán giả (`ticketbox-web/src/app/concerts`) và Admin Dashboard (`ticketbox-web/src/app/admin`) viết bằng Next.js. |
| **Tầng Mobile App** | [`ticketbox-checker/`](ticketbox-checker) | React Native/Expo app. SQLite local-first (`ticketbox-checker/src/db`), logic quét QR offline (`ticketbox-checker/src/service`). |
| **Nginx Proxy** | [`nginx/`](nginx) | Cấu hình định tuyến `/api/**` sang Monolith API và các trang giao diện sang Web App tại [`nginx.conf`](nginx/nginx.conf). |
| **Module Auth & RBAC** | [`com.ticketbox.auth`](api/src/main/java/com/ticketbox/auth) | Đăng ký, đăng nhập, bảo quyền qua JWT và `SecurityConfig`. Xử lý nâng cấp token (`authVersion`) để thu hồi quyền từ xa. |
| **Module Waiting Room** | [`com.ticketbox.ticket` (Queue)](api/src/main/java/com/ticketbox/ticket/service) | [`QueueAdmissionService.java`](api/src/main/java/com/ticketbox/ticket/service/QueueAdmissionService.java), `RedisQueueStore.java` - Logic hàng đợi FIFO trên Redis, cấp token hàng chờ khi mở bán. |
| **Module Purchase & Idempotency** | [`com.ticketbox.ticket` (Purchase)](api/src/main/java/com/ticketbox/ticket/service) | [`TicketPurchaseService.java`](api/src/main/java/com/ticketbox/ticket/service/TicketPurchaseService.java), `PurchaseLimitCounter.java`, `OrderExpiryService.java` - Logic đặt vé, trừ kho, chống overselling, và dọn dẹp đơn hết hạn. |
| **Module Payment Callback** | [`com.ticketbox.payment`](api/src/main/java/com/ticketbox/payment) | Xử lý redirect và Webhook (IPN/Callback) từ MoMo/VNPAY. Cấu hình Circuit Breaker bảo vệ thanh toán. |
| **Module Check-in & Sync** | [`com.ticketbox.checkin`](api/src/main/java/com/ticketbox/checkin) | Soát vé phía server. Nhận sync batch từ mobile, xử lý ghi nhận check-in trùng lặp (`checkin_conflicts`), phân quyền ca trực cho checker. |
| **Module AI Bio** | [`com.ticketbox.aibio`](api/src/main/java/com/ticketbox/aibio) | Trích xuất PDF press-kit bằng Apache PDFBox và sinh bio tiếng Việt qua Llama API bằng `@Async` và NVIDIA client. |
| **Module CSV Guest Import** | [`com.ticketbox.vip`](api/src/main/java/com/ticketbox/vip) | [`VipGuestImportService.java`](api/src/main/java/com/ticketbox/vip/service/VipGuestImportService.java) - Tiến trình watcher đọc file CSV nhãn hàng tải lên, chuẩn hóa số điện thoại, lọc trùng lặp và ghi DB. |
| **Module Transactional Outbox** | [`com.ticketbox.notification`](api/src/main/java/com/ticketbox/notification) | Worker quét bảng `notification_outbox` gửi email xác nhận mua vé phi đồng bộ qua SMTP. Xử lý retry khi gửi mail lỗi. |
| **Cơ sở dữ liệu & Di cư** | [`api/src/main/resources/db/migration/`](api/src/main/resources/db/migration) | Các file SQL di cư của Flyway (`V1` đến `V24`), định nghĩa cấu trúc bảng bền vững cho PostgreSQL. |

---

### Sơ đồ Use Cases (Use Case Diagram)

Dưới đây là sơ đồ mô tả các tác nhân (Actors) chính và các chức năng nghiệp vụ (Use Cases) tương ứng trong hệ thống TicketBox:

```mermaid
graph LR
    classDef actor fill:#f3f4f6,stroke:#374151,stroke-width:2px,color:#111827;
    classDef uc fill:#fff,stroke:#4b5563,stroke-width:1.5px,color:#1f2937;

    %% Actors
    Audience["Khán giả (Audience)"]:::actor
    Organizer["Ban tổ chức (Organizer)"]:::actor
    Checker["Nhân sự soát vé (Checker)"]:::actor

    %% Use Cases for Audience
    subgraph UC_Audience ["Phân hệ Khán giả"]
        UC1(["Xem Concert & Sơ đồ ghế"]):::uc
        UC2(["Xếp hàng chờ (Waiting Room)"]):::uc
        UC3(["Thanh toán & Đặt vé"]):::uc
        UC4(["Nhận E-Ticket QR"]):::uc
    end

    %% Use Cases for Organizer
    subgraph UC_Organizer ["Phân hệ Ban tổ chức"]
        UC5(["Quản lý Concert (CRUD)"]):::uc
        UC6(["Cấu hình Vé & Giới hạn per-user"]):::uc
        UC7(["Upload PDF → Sinh AI Artist Bio"]):::uc
        UC8(["Import CSV Khách VIP"]):::uc
        UC9(["Giám sát doanh thu & Xử lý trùng lặp"]):::uc
    end

    %% Use Cases for Checker
    subgraph UC_Checker ["Phân hệ Soát vé"]
        UC10(["Đồng bộ Assignments ca trực"]):::uc
        UC11(["Quét QR Soát vé (Online/Offline)"]):::uc
        UC12(["Kiểm tra & Check-in khách VIP"]):::uc
    end

    %% Associations
    Audience --> UC1
    Audience --> UC2
    Audience --> UC3
    Audience --> UC4

    Organizer --> UC5
    Organizer --> UC6
    Organizer --> UC7
    Organizer --> UC8
    Organizer --> UC9

    Checker --> UC10
    Checker --> UC11
    Checker --> UC12
```

### Sơ đồ Lớp (Class Diagram)

Dưới đây là sơ đồ mô tả các lớp thực thể dữ liệu chính (Core Domain Entities) và mối quan hệ giữa chúng trong hệ sinh thái TicketBox:

```mermaid
classDiagram
    class User {
        +UUID id
        +String email
        +String role
        +String passwordHash
        +int authVersion
        +String status
    }
    class Concert {
        +UUID id
        +String name
        +String description
        +String venue
        +OffsetDateTime eventDate
        +String status
        +String eventCode
        +String artistBio
        +String artistBioDraft
        +String bioStatus
        +String seatMapSvg
    }
    class TicketType {
        +UUID id
        +UUID concertId
        +String name
        +String zone
        +Long price
        +int totalQuantity
        +int remainingQuantity
        +OffsetDateTime saleOpensAt
        +int perUserLimit
    }
    class Order {
        +UUID id
        +UUID userId
        +String status
        +Long totalPrice
        +String idempotencyKey
        +OffsetDateTime expiresAt
        +OffsetDateTime createdAt
    }
    class OrderItem {
        +UUID id
        +UUID orderId
        +UUID ticketTypeId
        +int quantity
        +Long price
    }
    class Ticket {
        +UUID id
        +UUID orderId
        +UUID ticketTypeId
        +String ticketCode
        +String secureToken
        +String status
    }
    class CheckIn {
        +UUID id
        +UUID ticketId
        +UUID checkerId
        +String deviceId
        +String gateId
        +String laneId
        +OffsetDateTime checkedAt
        +boolean isOffline
        +String syncStatus
    }
    class VipGuest {
        +UUID id
        +UUID concertId
        +String guestName
        +String phoneHash
        +String seatZone
        +boolean entered
        +OffsetDateTime enteredAt
    }

    User "1" --> "*" Order : places
    Concert "1" *-- "*" TicketType : contains
    Concert "1" --> "*" VipGuest : invites
    TicketType "1" --> "*" Ticket : instantiates
    Order "1" *-- "*" OrderItem : contains
    Order "1" --> "*" Ticket : issues
    TicketType "1" --> "*" OrderItem : references
    Ticket "1" -- "0..1" CheckIn : verified_by
```

---



## 1. Các Kiểu Kiến Trúc Phần Mềm (Software Architecture Styles)

| Kiểu Kiến Trúc | Khái Niệm | Điều Kiện Phù Hợp | Hạn Chế / Rủi Ro | Áp dụng trong TicketBox |
| :--- | :--- | :--- | :--- | :--- |
| **Monolith** *(Kiến trúc đơn khối)* | Tất cả mã nguồn, logic nghiệp vụ và dữ liệu nằm chung trong một ứng dụng duy nhất, không chia ranh giới rõ ràng. | Dự án siêu nhỏ, MVP nhanh để kiểm chứng ý tưởng, đội phát triển từ 1-2 người. | Code dễ biến thành "Spaghetti" (rối rắm), khó bảo trì, khó chia việc khi đội ngũ đông lên. | Không áp dụng trực tiếp; cấu trúc này quá sơ khai cho yêu cầu bảo trì dài hạn. |
| **Modular Monolith** *(Đơn khối phân rã module)* | Một khối triển khai duy nhất (single deployment) nhưng mã nguồn được phân rã thành các module/package độc lập có ranh giới rõ ràng. | Dự án quy mô trung bình-lớn, đội ngũ nhỏ (1-5 người), muốn phát triển nhanh nhưng vẫn giữ thiết kế sạch và chuẩn bị sẵn cho microservices. | Vẫn chia sẻ chung tài nguyên (CPU/RAM/DB), một module bị rò rỉ bộ nhớ (OOM) có thể làm sập toàn bộ tiến trình (process). | **Kiến trúc lõi của backend API** (Spring Boot). Các module `concert`, `purchase`, `payment`, `checkin`, `notification`, `ai-bio` được phân rã theo gói Java riêng biệt. |
| **Microservices** *(Kiến trúc vi dịch vụ)* | Hệ thống được chia thành nhiều dịch vụ độc lập, chạy trên các tiến trình/container riêng, giao tiếp qua API mạng. | Hệ thống quy mô khổng lồ, hàng trăm lập trình viên, cần scale độc lập từng phần có tải khác biệt lớn. | Cực kỳ phức tạp trong vận hành: độ trễ mạng, distributed tracing, phân rã transaction phức tạp (Saga pattern). | Không áp dụng cho backend chính để giảm tải vận hành cho đồ án học thuật, nhưng tách biệt rõ rệt hai Client: Web (Next.js) và Checker App (React Native). |
| **Event-driven** *(Kiến trúc hướng sự kiện)* | Các thành phần giao tiếp phi đồng bộ thông qua việc phát và tiêu thụ sự kiện (Events) qua một Message Broker. | Các luồng xử lý hậu kỳ mất thời gian, cần tách biệt luồng ghi chính để tăng tốc độ phản hồi client. | Khó gỡ lỗi (debug), có thể xảy ra race condition nếu các sự kiện đến sai thứ tự, đòi hỏi xử lý idempotent. | Áp dụng cho luồng thông báo vé và cập nhật Server-Sent Events (SSE) qua **Redis Pub/Sub** và cơ chế **Transactional Outbox**. |

---

## 2. Thiết Kế Module (Module Design Principles)

Kiến trúc Modular Monolith của TicketBox được xây dựng dựa trên các nguyên tắc thiết kế phần mềm cốt lõi để đảm bảo khả năng mở rộng lâu dài và khả năng tách thành Microservices khi cần:

*   **High Cohesion (Tính co cụm cao)**: Mỗi module chịu trách nhiệm duy nhất cho một miền nghiệp vụ (domain) xác định và chứa toàn bộ logic, bảng cơ sở dữ liệu và API liên quan đến miền đó.
    *   *Ví dụ trong TicketBox*: 
        *   **Module `payment`**: Đảm nhận toàn bộ chu kỳ thanh toán. Module chứa các lớp nghiệp vụ như `PaymentService` (xử lý gọi REST sang cổng đối tác VNPAY/MoMo), `PaymentCallbackHandler` (xử lý chữ ký bảo mật trả về từ Gateway), và `PaymentWebhookController`. Module này tuyệt đối không chứa logic đặt vé hay kiểm soát hàng chờ.
        *   **Module `ai-bio`**: Đóng gói toàn bộ logic trích xuất PDF và sinh bio nghệ sĩ. Chứa lớp `PdfTextExtractor` (sử dụng Apache PDFBox trích xuất text) và `ArtistBioGenerator` (giao tiếp với NVIDIA Llama API). Module hoàn toàn cô lập với các module nghiệp vụ giao dịch tài chính để tránh rủi ro bảo mật và quá tải tài nguyên.
*   **Low Coupling (Tính liên kết lỏng)**: Giảm thiểu tối đa sự phụ thuộc trực tiếp giữa các module, triệt tiêu sự phụ thuộc lẫn nhau khi chạy (runtime dependency).
    *   *Ví dụ trong TicketBox*:
        *   **Giao tiếp giữa `checkin` và `purchase`**: Nhân sự soát vé tại cổng cần xác minh vé (`ticket`) có hợp lệ hay không. Thay vì module `checkin` import thực tế bảng `orders` của module `purchase` (gây liên kết chặt), module `checkin` chỉ giao tiếp thông qua interface hoặc API quy định sẵn. Nếu cấu trúc DB của bảng `orders` thay đổi (như thêm cột discount), module soát vé `checkin` hoàn toàn không bị ảnh hưởng.
        *   **Giao tiếp phi đồng bộ qua `notification`**: Khi đặt vé thành công, module `purchase` không trực tiếp gọi dịch vụ gửi Mail/SMS. Thay vào đó, nó ghi sự kiện vào bảng `notification_outbox`. Module `notification` chạy ngầm, đọc dữ liệu này để xử lý phi đồng bộ, triệt tiêu sự phụ thuộc thời gian chạy (runtime coupling).
*   **Separation of Concerns (Phân tách mối quan tâm)**: Tách riêng các tầng xử lý (Controller lo định tuyến và HTTP, Service lo nghiệp vụ, Repository lo truy vấn dữ liệu).
    *   *Ví dụ trong TicketBox*:
        *   Trong luồng mua vé, **Controller** chỉ làm nhiệm vụ validate đầu vào HTTP (check format request), trích xuất JWT, phân quyền qua `@PreAuthorize` và định tuyến. Tầng **Service** (`TicketPurchaseService`) lo logic nghiệp vụ đặt vé (check per-user limit và trừ số lượng kho vé). Tầng **Repository** (`TicketTypeRepository`) sử dụng Spring Data JPA để tương tác SQL. Sự tách biệt này giúp bảo trì code dễ dàng và viết Unit Test độc lập.
*   **Information Hiding (Ẩn giấu thông tin)**: Giấu kín chi tiết cài đặt và cấu trúc dữ liệu bên trong module, chỉ phơi bày những gì cần thiết qua interface công khai.
    *   *Ví dụ trong TicketBox*:
        *   **Ký số QR Code**: Logic sinh khóa và thuật toán mã hóa bất đối xứng EdDSA/RS256 để ký mã QR e-ticket được đóng gói kín trong `QrSignatureService`. Các thành phần bên ngoài chỉ được gọi hàm public `generateSignedToken(...)` và nhận về một chuỗi ký tự Token, mà hoàn toàn không tiếp xúc với khóa bí mật (Private Key) được lưu trữ an toàn trong các biến môi trường cấu hình của hệ thống.
        *   **Checker Assignments**: Module soát vé ẩn giấu cơ chế mapping vị trí cụ thể của checker (cổng GATE-A, làn LANE-1). Mobile App soát vé khi tải dữ liệu online chỉ nhận về một `KeyBundle` chứa Public Key và danh sách vé hợp lệ cho ca trực đó, ẩn giấu cấu trúc DB chi tiết của bảng `checker_gate_assignments`.

---

## 3. Nhất Quán Dữ Liệu (Consistency Models)

Hệ thống TicketBox ưu tiên độ chính xác nghiệp vụ nhưng vẫn tối ưu hóa hiệu năng bằng cách kết hợp linh hoạt cả 3 mức độ nhất quán:

```mermaid
graph TD
    classDef strong fill:#f43f5e,stroke:#fff,stroke-width:2px,color:#fff;
    classDef eventual fill:#eab308,stroke:#fff,stroke-width:2px,color:#fff;
    classDef weak fill:#3b82f6,stroke:#fff,stroke-width:2px,color:#fff;

    root["Chiến lược Nhất quán dữ liệu trong TicketBox"] --> strong["Strong Consistency<br/>(Nhất quán mạnh)"]:::strong
    root --> eventual["Eventual Consistency<br/>(Nhất quán sau cùng)"]:::eventual
    root --> weak["Weak Consistency<br/>(Nhất quán yếu)"]:::weak

    strong --> s1["Trừ kho vé<br/>(Conditional Update / SELECT FOR UPDATE)"]
    strong --> s2["Chống quét trùng vé tại cổng<br/>(Check-ins UNIQUE constraint)"]
    strong --> s3["Idempotency key bảo đảm thanh toán"]

    eventual --> e1["Cache availability số lượng vé<br/>(Redis TTL 10s)"]
    eventual --> e2["Transactional Outbox gửi mail / SSE"]
    eventual --> e3["Đồng bộ soát vé offline từ SQLite lên"]

    weak --> w1["Token Bucket Rate-limit (Redis Fast-path)"]
    weak --> w2["Thống kê lượt click xem concert"]
```

1.  **Strong Consistency (Nhất quán mạnh)**:
    *   *Khái niệm*: Mọi thao tác đọc đều nhận được dữ liệu mới nhất vừa ghi.
    *   *Khi nào dùng*: Luồng trừ kho vé (`remaining_quantity`), xác thực trạng thái đơn hàng (`PAID`), và soát vé để chống vé giả/quét trùng.
    *   *Lợi ích & Đánh đổi*: Đảm bảo không xảy ra bán quá số vé (overselling) hoặc trốn vé, nhưng làm giảm throughput (băng thông) do phải lock database (conditional updates / `SELECT FOR UPDATE`).
    *   *Ví dụ chi tiết*:
        *   **Trừ kho vé**: Để tránh race condition bán quá số vé khi hàng vạn người lướt mua cùng lúc, hệ thống sử dụng câu lệnh SQL conditional update:
            `UPDATE ticket_types SET remaining_quantity = remaining_quantity - :qty WHERE id = :id AND remaining_quantity >= :qty`
            Thao tác này khóa hàng dữ liệu (row-level lock) ở tầng database PostgreSQL và chỉ thành công nếu điều kiện `remaining_quantity >= :qty` thỏa mãn. Nếu hai request đồng thời cố gắng mua chiếc vé cuối cùng, giao dịch của request thứ hai sẽ rollback.
        *   **Chống quét trùng vé**: Bảng `checkins` định nghĩa khóa duy nhất `UNIQUE (ticket_id)`. Bất kỳ nỗ lực chèn dòng check-in thứ hai cho cùng một vé nào đều bị chặn ngay lập tức ở tầng DB với lỗi `UniqueViolationException`, đảm bảo tính nhất quán mạnh ngay cả dưới tải phân tán.
2.  **Eventual Consistency (Nhất quán sau cùng)**:
    *   *Khái niệm*: Dữ liệu ghi không cập nhật tức thì tới mọi nơi, nhưng sẽ hội tụ về trạng thái đúng sau một khoảng trễ ngắn.
    *   *Khi nào dùng*: Số lượng vé trống hiển thị trên Seat Map (Next.js Cache-aside), tiến trình gửi email xác nhận đặt vé, và đồng bộ dữ liệu check-in offline từ SQLite lên Monolith.
    *   *Lợi ích & Đánh đổi*: Tăng tải đáng kể cho hệ thống, phản hồi người dùng tức thì; đánh đổi bằng việc hiển thị số vé còn lại có thể bị lệch tối đa 10 giây (chấp nhận được vì luồng thanh toán thực tế vẫn check DB mạnh).
    *   *Ví dụ chi tiết*:
        *   **Redis Cache-aside**: Khi mua vé thành công, hệ thống phát sinh sự kiện để xóa cache Redis, hoặc để cache tự động hết hạn sau 10 giây (TTL = 10s). Người dùng lướt web sẽ đọc từ Redis trước (độ trễ tối đa 10 giây). Điều này giúp giảm tải đọc cho DB mà vẫn hội tụ về số liệu đúng sau vài giây.
        *   **Transactional Outbox**: Gửi email và in-app notification. Transaction mua vé ghi thông tin email vào `notification_outbox` và commit. Worker quét bảng này sau mỗi 2 giây để gửi email qua SMTP. Nếu SMTP server bị chậm, email sẽ được gửi lại (retry) cho đến khi thành công, đảm bảo tính nhất quán sau cùng của hệ thống thông báo.
        *   **Offline Check-in Replay**: Máy scanner lưu lịch sử quét vào SQLite local. Khi có mạng, nó gửi batch request `/api/checkins/batch` lên Monolith. Hệ thống ghi nhận tuần tự vào PostgreSQL. Các thiết bị quét offline có thể quét trùng vé, nhưng khi đồng bộ lên DB, transaction tuần tự sẽ phát hiện ra trùng lặp và chuyển trạng thái quét trùng thành `CONFLICT`.
3.  **Weak Consistency (Nhất quán yếu)**:
    *   *Khái niệm*: Không cam kết dữ liệu đọc sẽ luôn hội tụ về giá trị mới nhất.
    *   *Khi nào dùng*: Rate limiter bucket tokens, ghi nhận log phân tích hoạt động.
    *   *Lợi ích & Đánh đổi*: Tốc độ ghi cực nhanh, không gây block; rủi ro là dữ liệu có thể bị mất mát nhẹ trong kịch bản crash.
    *   *Ví dụ chi tiết*:
        *   **Rate Limiting**: Dùng lệnh `EVAL` của Redis để chạy script Lua kiểm tra và trừ token trong bucket. Nhằm tối ưu hóa hiệu năng, hệ thống áp dụng chiến lược *fail-open*: nếu Redis gặp sự cố kết nối, bộ lọc API sẽ bỏ qua kiểm tra rate-limiting (cho phép đi qua) để ưu tiên độ sẵn sàng (Availability). Sự đánh đổi là bot có thể spam trong thời gian Redis sập, nhưng hệ thống vẫn không bị treo cứng.

---

## 4. Thuộc Tính Chất Lượng Phần Mềm (Software Quality Attributes)

*   **Hiệu năng (Performance)**: Phản hồi nhanh dưới tải cao nhờ Redis cache lưu trữ thông tin concert tĩnh và dùng Spring Boot Virtual Threads (Java 25) để tối ưu luồng xử lý I/O.
*   **Khả năng mở rộng (Scalability)**: Thiết kế stateless cho phép scale ngang (horizontal scaling) nhiều container backend API phía sau Nginx load balancer; Redis Pub/Sub đồng bộ luồng SSE.
*   **Tính sẵn sàng (Availability)**: Checker App sử dụng cơ chế SQLite local-first, đảm bảo soát vé hoạt động 100% tại sân vận động mất sóng. Luồng mua vé tiếp tục hoạt động kể cả khi AI Bio hay CSV Import gặp sự cố nhờ phân tách module.
*   **Độ tin cậy (Reliability)**: Đảm bảo không mất mát dữ liệu tài chính/đơn hàng nhờ PostgreSQL ACID transactions và Transactional Outbox pattern chống lỗi mất email/thông báo.
*   **Bảo mật (Security)**: Phân quyền chặt chẽ bằng Role-Based Access Control (RBAC) 3 vai trò (`ORGANIZER`, `CHECKER`, `AUDIENCE`) qua JWT, khoá chữ ký bất đối xứng ký QR e-ticket tránh giả mạo.
*   **Khả năng bảo trì (Maintainability)**: Toàn bộ API được kiểm tra nghiêm ngặt thông qua OpenSpec CLI để đảm bảo các thay đổi không phá vỡ contract hoạt động.

---

## 5. Các Mẫu Thiết Kế Phục Hồi (Resilience Patterns)

| Resilience Pattern | Khái Niệm | Khi Nào Sử Dụng | Lợi Ích | Đánh Đổi / Rủi Ro | Áp dụng trong TicketBox |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Circuit Breaker** *(Ngắt mạch)* | Ngăn hệ thống tiếp tục gọi đến một dịch vụ bên ngoài đang bị lỗi liên tục, chuyển sang trạng thái "tripped" để trả về lỗi nhanh. | Gọi API cổng thanh toán (VNPAY/MoMo), gọi API NVIDIA AI Bio. | Tránh nghẽn thread pool chính của hệ thống, giúp hệ thống không bị kéo sập theo đối tác. | Cần thiết kế giao diện hạ cấp và xử lý lỗi lịch sự phía client. | Cấu hình qua Resilience4j cho kết nối VNPAY/MoMo. |
| **Bulkhead** *(Vách ngăn)* | Chia nhỏ tài nguyên (ví dụ chia nhỏ thread pool) cho từng tác vụ riêng biệt để lỗi ở phần này không ảnh hưởng phần khác. | Các tác vụ nặng về I/O hoặc CPU chạy nền. | Đảm bảo luồng đặt vé chính luôn có đủ CPU/RAM và Thread, dù import CSV hay AI Bio đang chạy cạn kiệt tài nguyên. | Tăng độ phức tạp khi cấu hình và quản lý tài nguyên máy chủ. | Tách biệt Thread Pool xử lý `@Async` cho việc import CSV và xử lý PDF. |
| **Timeout** *(Thời hạn chờ)* | Định nghĩa thời gian tối đa để chờ một dịch vụ phản hồi; nếu quá hạn sẽ tự động ngắt kết nối. | Mọi cuộc gọi HTTP ra bên ngoài hoặc truy vấn DB. | Tránh việc luồng (Thread) bị giữ vô hạn tạo nên nghẽn cổ chai. | Có thể ngắt kết nối sớm khi dịch vụ đối tác chỉ đang bị chậm tạm thời. | `NVIDIA_REQUEST_TIMEOUT` (30s), PDF Extraction Timeout (10s). |
| **Retry với Exponential Backoff** | Tự động gọi lại dịch vụ bị lỗi sau một khoảng thời gian tăng dần theo cấp số nhân (ví dụ: chờ 1s, 2s, 4s, 8s...). | Các lỗi kết nối mạng tạm thời (transient errors). | Tăng cơ hội thành công của tác vụ mà không làm quá tải dịch vụ đối tác. | Nếu không giới hạn số lần retry có thể tạo ra hiệu ứng DDoS ngược đối tác. | Cấu hình tối đa 2 lần retry cho API sinh Bio nghệ sĩ. |
| **Graceful Degradation** *(Hạ cấp dịch vụ)* | Tắt bớt các tính năng phụ hoặc trả về dữ liệu cũ/mẫu khi có lỗi, thay vì hiển thị màn hình trắng. | Khi cổng thanh toán hoặc dịch vụ AI gặp sự cố. | Giữ trải nghiệm người dùng không bị đứt quãng hoàn toàn. | Đòi hỏi thiết kế frontend phức tạp để ẩn/hiện tính năng linh hoạt. | Khi VNPAY lỗi, nút thanh toán chuyển sang chế độ vô hiệu hóa, thông báo lỗi lịch sự, các trang xem concert vẫn hoạt động bình thường. |

---

## 6. Thiết Kế Hệ Thống Chịu Tải Cao (High-Load Architecture)

Để giải quyết bài toán tải đột biến khi mở bán (ví dụ: 80.000 người truy cập cùng lúc), hệ thống áp dụng chiến lược phòng thủ nhiều lớp:

```mermaid
sequenceDiagram
    autonumber
    actor User as Khán giả / Bot
    participant Nginx as Nginx Load Balancer
    participant RateLimit as Redis Rate Limiter
    participant Queue as Redis Waiting Room (FIFO)
    participant Monolith as API Server (Spring Boot)
    participant Cache as Redis Cache
    participant DB as PostgreSQL (ACID)

    User->>Nginx: Request mua vé / xem trang
    Nginx->>RateLimit: Check Token Bucket
    alt Rate Limit Vượt Ngưỡng
        RateLimit-->>User: Trả về lỗi 429 Too Many Requests
    else Rate Limit Hợp Lệ
        Nginx->>Queue: Kiểm tra Token hàng chờ
        alt Chưa được Admit
            Queue-->>User: Trả về giao diện Hàng Chờ (Waiting Room)
        else Đã được Admit (Admitted)
            Queue->>Monolith: Forward Request Mua Vé
            Monolith->>Cache: Đọc thông tin Concert & Kho vé
            alt Cache Miss
                Monolith->>DB: Đọc dữ liệu thực tế
                DB-->>Monolith: Trả về dữ liệu
                Monolith->>Cache: Ghi đè Cache (TTL 10s)
            else Cache Hit
                Cache-->>Monolith: Trả về dữ liệu từ Cache
            end
            Monolith->>DB: Thực hiện trừ kho & tạo Order (Atomic Conditional Update)
            DB-->>Monolith: Giao dịch thành công
            Monolith-->>User: Trả về QR Code Chữ ký số vé (EdDSA)
        end
    end
```

### Các cơ chế chịu tải cao được áp dụng:

| Cơ chế | Mô tả ngắn | Cách TicketBox áp dụng | Đánh đổi / Rủi ro |
| :--- | :--- | :--- | :--- |
| **Load Balancing** | Điều phối request đều qua các server backend. | **Nginx** reverse proxy chia tải giữa các container chạy ứng dụng Web và API. | Tăng thêm một hop mạng trung gian, cần cấu hình chứng chỉ TLS tập trung. |
| **Horizontal Scaling** | Nhân bản các server ứng dụng để chạy song song. | Thiết kế API hoàn toàn **stateless** (dùng JWT thay vì session lưu ở RAM) để scale ngang API container. | Phức tạp trong đồng bộ Server-Sent Events (giải quyết bằng Redis Pub/Sub). |
| **Waiting Room** | Redis FIFO queue giữ chân lưu lượng đột biến ở cổng vào. | Tách luồng: User chờ ở hàng đợi Redis, Backend chạy một cron-job nhả dần user vào luồng mua vé. | Tạo cảm giác chờ đợi cho người dùng (user friction), cần tối ưu luồng Token hàng chờ. |
| **Rate Limiting** | Giới hạn số lượng request trong một chu kỳ thời gian. | Thuật toán **Token Bucket** lưu trạng thái trên Redis để bảo vệ các API khỏi việc spam brute-force. | Có thể chặn nhầm người dùng hợp lệ nếu cấu hình quá khắt khe (giải quyết bằng cơ chế fail-open). |
| **Backpressure** | Kiểm soát luồng công việc nền để tránh sập hệ thống. | Thread Pool của tác vụ nặng (nhập CSV, AI bio) giới hạn size hàng đợi, chặn luồng nạp nếu quá tải. | Các tác vụ nền có độ trễ cao hơn; người dùng phải chờ trạng thái xử lý cập nhật lâu hơn. |

---

## 7. Đánh Đổi Trong Thiết Kế (Architectural Trade-offs)

Thiết kế kiến trúc là nghệ thuật chọn lựa sự đánh đổi. Trong TicketBox, ba quyết định đánh đổi lớn bao gồm:

1.  **Lựa chọn Modular Monolith thay vì Microservices**:
    *   *Được*: Triển khai nhanh, giao dịch ACID trong database hoạt động hoàn hảo, dễ test cục bộ.
    *   *Mất (Đánh đổi)*: Khó scale độc lập từng phần (nếu luồng mua vé chịu tải 90% CPU, ta phải scale cả cục Monolith thay vì chỉ scale module Purchase).
2.  **Chấp nhận Eventual Consistency trên Seat Map (10s Cache TTL)**:
    *   *Được*: Database PostgreSQL giảm được 95% lượng truy vấn đọc trạng thái ghế trống khi hàng vạn người lướt xem concert.
    *   *Mất (Đánh đổi)*: Người dùng có thể thấy số ghế trống bị lệch nhẹ tối đa 10 giây. Để bù đắp, khi người dùng thực sự bấm đặt vé, hệ thống sẽ kiểm tra trực tiếp cơ sở dữ liệu (Strong Consistency) để đảm bảo không oversell.
3.  **Soát vé Offline Gate-Scoped (SQLite Local-first)**:
    *   *Được*: Đảm bảo cổng soát vé hoạt động trơn tru kể cả khi sân vận động bị mất hoàn toàn kết nối mạng.
    *   *Mất (Đánh đổi)*: Rủi ro "Double Scan" xuyên thiết bị (hai máy scanner offline cùng quét một vé ở hai cổng khác nhau). Hệ thống chấp nhận rủi ro này và xử lý bằng cách phân luồng: giới hạn cụ thể vé khu vực nào chỉ được quét ở cổng/làn đó (Gate-scoped), và đẩy conflict về trang quản trị để ban tổ chức đối soát sau khi sync (Reconciliation).

---

## 8. 10 Câu Hỏi Phản Biện Thường Gặp Khi Bảo Vệ Đồ Án (Mock Q&A)

1.  **Tại sao hệ thống sử dụng Modular Monolith chứ không phải Microservices khi đề bài giả định có tới 80.000 truy cập đồng thời?**
    *   *Trả lời*: modular monolith giúp ta tối ưu hóa tốc độ phát triển và duy trì tính toàn vẹn dữ liệu cực kỳ tốt thông qua transactions của PostgreSQL. Dưới tải 80.000 truy cập, cổ chai thực sự nằm ở Database chứ không phải ở CPU của API Server. Bằng cách sử dụng Redis Waiting Room ở cổng vào và Token Bucket rate-limiter, ta đã hấp thụ hết xung tải đột biến từ trước khi nó chạm vào database. Do đó, chi phí vận hành phức tạp của microservices là không cần thiết.
2.  **Cơ chế Redis Waiting Room hoạt động như thế nào để đảm bảo tính công bằng (FIFO)?**
    *   *Trả lời*: Khi một concert kích hoạt chế độ mở bán nóng, mọi yêu cầu mua vé đều phải đi qua Redis. Hệ thống dùng Redis Sorted Set (ZSET) với score là timestamp để xếp hàng người dùng. Backend API sẽ định kỳ (ví dụ mỗi giây) admit một batch người dùng (ví dụ 100 người) bằng cách cấp cho họ một JWT Admission Token ngắn hạn. Chỉ những ai có Admission Token mới có quyền gọi API `/purchase` để đặt vé.
3.  **Nếu Redis bị sập đột ngột (Single Point of Failure), hệ thống của bạn sẽ ứng phó ra sao?**
    *   *Trả lời*: Hệ thống áp dụng triết lý *"Redis tăng tốc, PostgreSQL bảo đảm"*. 
        *   Nếu Redis mất, tầng Cache-aside sẽ tự động chuyển hướng đọc trực tiếp (read-through) vào PostgreSQL. 
        *   Hàng đợi Waiting Room sẽ kích hoạt cơ chế *fail-closed* để tạm dừng nhận đơn hàng mới nhằm bảo vệ database khỏi bị đè sập. 
        *   Tầng Rate Limiter sẽ kích hoạt cơ chế *fail-open* có kèm cảnh báo log để tránh chặn nhầm khách hàng thật.
4.  **Làm sao bạn giải quyết bài toán chống quét trùng vé (Double Scan) trong kịch bản soát vé offline hoàn toàn?**
    *   *Trả lời*: Trong trạng thái offline, các thiết bị scanner không thể giao tiếp với nhau để biết vé đã được quét ở máy khác hay chưa. Chúng ta giải quyết bằng hai lớp bảo vệ:
        *   *Lớp 1 (Vận hành)*: Phân chia luồng (Gate-scoped). Ví dụ, vé SVIP chỉ được cấu hình quét ở Gate A, vé GA ở Gate B. Scanner Gate A chỉ cache dữ liệu vé SVIP, loại bỏ khả năng một vé SVIP bị quét ở cổng GA.
        *   *Lớp 2 (Hệ thống)*: Khi khôi phục kết nối, thiết bị sync batch check-in lên backend. Nếu phát hiện trùng lặp, dòng quét đầu tiên (theo timestamp quét thực tế) sẽ được ghi nhận hợp lệ, dòng quét sau sẽ bị đánh dấu trạng thái `CONFLICT` vào bảng `checkin_conflicts` để hiển thị trên Dashboard Admin cho BTC xử lý thủ công.
5.  **Tại sao lại chọn EdDSA thay vì RSA hay HMAC để ký QR Code e-ticket?**
    *   *Trả lời*: Chúng ta cần một chữ ký số bất đối xứng (để thiết bị checker có thể xác thực offline bằng Public Key mà không sợ lộ Private Key dùng để ký vé trên Monolith). EdDSA (Ed25519) được chọn thay vì RSA vì nó sinh ra chữ ký số có độ dài cực ngắn (chỉ 64 bytes) nhưng độ bảo mật tương đương RSA 3072-bit. Chữ ký ngắn giúp mã QR đơn giản hơn, dễ quét nhanh bằng camera điện thoại của nhân sự soát vé dưới điều kiện ánh sáng yếu tại cổng.
6.  **Transactional Outbox giúp ích gì trong việc gửi Email đặt vé thành công?**
    *   *Trả lời*: Nếu ta gửi email trực tiếp ngay trong transaction đặt vé, khi SMTP server bị chậm hoặc lỗi, nó sẽ block transaction đó, gây treo DB. Ngoài ra nếu gửi mail thành công nhưng transaction DB bị rollback ở giây cuối, khách hàng sẽ nhận được mail báo có vé nhưng thực tế DB không lưu vé. Transactional Outbox ghi log gửi mail vào bảng `notification_outbox` trong cùng transaction đặt vé. Một worker nền độc lập sẽ quét bảng này để gửi đi, đảm bảo email chỉ gửi khi giao dịch DB đã commit thành công (At-least-once delivery).
7.  **Sự khác biệt giữa xử lý Concurrency bằng lock bi quan (Pessimistic Lock) và conditional update trong Postgres là gì? Bạn chọn cái nào và tại sao?**
    *   *Trả lời*: Pessimistic Lock (`SELECT ... FOR UPDATE`) khóa dòng dữ liệu lại làm các luồng khác phải xếp hàng chờ, dễ gây deadlocks và giảm throughput dưới tải cực cao. Chúng tôi sử dụng **Conditional Update** (`UPDATE ticket_types SET remaining_quantity = remaining_quantity - 1 WHERE id = :id AND remaining_quantity >= 1`). Đây là một dạng khóa lạc quan (Optimistic) ở tầng DB, tận dụng cơ chế lock dòng nội bộ của Postgres, giúp xử lý đồng thời cực nhanh mà không sợ bị nghẽn hay deadlock.
8.  **Tại sao AI Artist Bio lại yêu cầu duyệt thủ công (Draft Gate) thay vì tự động hiển thị công khai ngay sau khi NVIDIA API xử lý xong?**
    *   *Trả lời*: PDF press-kit tải lên là tài liệu từ bên thứ ba (untrusted data). Nếu chạy tự động, hệ thống đối mặt với hai rủi ro bảo mật lớn: (a) *Prompt Injection* (nội dung PDF chứa câu lệnh điều khiển mô hình AI bỏ qua hệ thống và sinh nội dung bậy bạ), (b) *Hallucination* (AI tự bịa ra thông tin sai lệch về nghệ sĩ). Việc đưa về trạng thái `DRAFT` bắt buộc BTC duyệt thủ công là chốt chặn cuối cùng bảo vệ uy tín nền tảng.
9.  **Làm thế nào hệ thống nhập CSV VIP chứa hàng vạn dòng mà không gây treo hay nghẽn bộ nhớ ứng dụng Spring Boot?**
    *   *Trả lời*: Chúng tôi áp dụng **Backpressure** bằng cách: không đọc toàn bộ file CSV vào bộ nhớ (tránh OOM), mà sử dụng thư viện OpenCSV để stream từng dòng. Tiến trình xử lý chạy phi đồng bộ (`@Async`) sử dụng một Thread Pool cấu hình giới hạn kích thước Queue. Khi hàng đợi đầy, bộ xử lý áp dụng chính sách chặn (blocking/backpressure) để tạm dừng đọc file cho đến khi các thread giải phóng bớt công việc.
10. **Bạn đã cấu hình Nginx như thế nào để tối ưu hiệu năng phục vụ Web Next.js và Spring Boot API?**
    *   *Trả lời*: Nginx được thiết lập làm Reverse Proxy đóng vai trò đầu mối TLS duy nhất (SSL termination). Nó định tuyến các request `/api/**` thẳng đến cổng `8080` của backend và các request tĩnh/frontend đến Next.js ở cổng `3000`. Nginx được cấu hình tối ưu bộ đệm (gzip compression), bật keep-alive connections đến backend, và định nghĩa kích thước tối đa cho body request nhằm ngăn chặn các cuộc tấn công DDoS upload file dung lượng lớn.
