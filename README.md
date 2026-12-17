# BtapLon_Nhom9

| Họ và tên | Vai trò & Nhiệm vụ |
| :--- | :--- |
| **Lê Quang Đạo** | **Nhóm trưởng, kiến trúc, DevOps và người dùng**<br>• Khởi tạo dự án và quy ước<br>• Thiết kế OOP và Class Diagram<br>• Module người dùng phía Server<br>• Điều phối và bàn giao |
| **Trần Giang Quang Minh** | **Backend Core, nghiệp vụ đấu giá và Concurrency**<br>• Chốt quy tắc nghiệp vụ (bước giá, thời gian mở/đóng phiên)<br>• Xử lý logic đặt giá (Bid) và kết thúc phiên đấu giá<br>• Đồng bộ luồng (Concurrency) tránh race condition, 2 người cùng thắng<br>• Xử lý ngoại lệ đấu giá và tính năng đặt giá tự động (Auto-Bidding) |
| **Trần Tuấn Kiệt** | **Server, Socket, DAO/lưu trữ và Sản phẩm**<br>• Dựng ServerSocket đa luồng và thiết kế giao thức (Protocol)<br>• Tạo DAO/Repository đọc/ghi dữ liệu (User, Item, Auction, Bid)<br>• Quản lý CRUD sản phẩm cho Seller<br>• Bắn sự kiện Realtime qua Socket (Observer Pattern) |
| **Kiều Đức Phát** | **JavaFX cơ bản, FXML và MVC phía Client**<br>• Dựng khung ứng dụng Client và điều hướng màn hình (MainApp)<br>• Giao diện Đăng ký / Đăng nhập và kiểm tra input<br>• Màn hình Danh sách & Chi tiết phiên đấu giá<br>• Màn hình Seller quản lý sản phẩm (thêm/sửa/xóa) |
| **Mai Thanh Bình** | **Màn hình đấu giá Realtime, UX lỗi và Kiểm thử tích hợp**<br>• Giao diện Đấu giá Realtime (nhận sự kiện qua Socket, Platform.runLater)<br>• Xử lý UX và hiển thị thông báo lỗi thân thiện<br>• Kiểm thử tích hợp End-to-End (chạy Server + nhiều Client)<br>• Báo cáo biểu đồ nâng cao (LineChart biến động giá) |

#  Hệ Thống Đấu Giá Trực Tuyến Thời Gian Thực (Real-time Auction System)

![Java](https://img.shields.io/badge/Java-17%2B-orange?style=flat-square&logo=openjdk)
![JavaFX](https://img.shields.io/badge/UI-JavaFX-blue?style=flat-square)
![Network](https://img.shields.io/badge/Network-TCP%20Socket-green?style=flat-square)

## 1. Mô tả bài toán và phạm vi hệ thống

### Bài toán
Xây dựng ứng dụng đấu giá trực tuyến mô hình **Client–Server** cho phép nhiều người dùng tham gia đấu giá đồng thời trong thời gian thực. Hệ thống giải quyết bài toán đồng bộ trạng thái phiên đấu giá, cập nhật mức giá cao nhất tức thì tới các người dùng đang theo dõi và tự động đóng phiên khi hết thời gian.

### Phạm vi hệ thống
- **Đối tượng người dùng (Phân quyền theo vai trò):**
    - **Seller (Người bán):** Đăng tải, chỉnh sửa, xóa sản phẩm và khởi tạo phiên đấu giá.
    - **Bidder (Người mua):** Xem danh sách phiên, theo dõi diễn biến giá thời gian thực và đặt giá thầu.
    - **Admin (Quản trị viên):** Quản lý và kiểm duyệt các phiên đấu giá trên hệ thống.
- **Phạm vi kỹ thuật:**
    - Ứng dụng Desktop giao diện JavaFX kết nối qua mạng nội bộ (LAN / Localhost) bằng giao thức TCP Socket (`ObjectInputStream` / `ObjectOutputStream`).
    - Lưu trữ dữ liệu bền vững bằng tệp nhị phân (`.dat`) kết hợp bộ nhớ đệm (RAM Cache) và đồng bộ hóa đa luồng, không phụ thuộc hệ quản trị cơ sở dữ liệu bên ngoài.

---

## 2. Công nghệ sử dụng, môi trường chạy và yêu cầu cài đặt

| Thành phần | Công nghệ / Yêu cầu |
| :--- | :--- |
| **Ngôn ngữ lập trình** | Java (JDK 17 trở lên; GitHub Actions CI cấu hình JDK 25) |
| **Giao diện người dùng (Client)** | JavaFX 21.0.6 (`javafx-controls`, `javafx-fxml`, `javafx-graphics`) |
| **Giao tiếp mạng (Network)** | Java TCP Socket (`java.net.ServerSocket`, `java.net.Socket`), Object Serialization |
| **Xử lý đa luồng & Lập lịch** | `ExecutorService` (FixedThreadPool 20 luồng), `ScheduledThreadPoolExecutor` (2 luồng daemon), `ConcurrentHashMap`, `ReentrantLock`, `synchronized` |
| **Lưu trữ dữ liệu (Persistence)** | Java File I/O (`ObjectInputStream` / `ObjectOutputStream`) lưu tại thư mục `data/` (hoặc `server/data/` tùy thư mục chạy) |
| **Kiểm thử & Công cụ phát triển** | JUnit 5 (5.10.0), Maven (đa module), JaCoCo (0.8.12), GitHub Actions CI, Gson (2.10.1), IntelliJ IDEA |
| **Môi trường chạy** | Windows / macOS / Linux; cổng mạng `8080` trống để khởi chạy Server |

### Yêu cầu cài đặt
1. Cài đặt **JDK 17+** và cấu hình biến môi trường `JAVA_HOME`.
2. Cài đặt **Maven** (hoặc sử dụng Maven tích hợp sẵn trong IntelliJ IDEA) để tự động tải các thư viện phụ thuộc (JavaFX, JUnit, Gson).
3. Clone mã nguồn từ nhánh mặc định của repository về máy và mở dự án dưới dạng **multi-module Maven Project** (`shared`, `server`, `client`). Có thể chạy `mvn clean test` tại thư mục gốc để build và kiểm thử.

---

## 3. Cấu trúc thư mục và các module chính

```text
BtapLon_Nhom9-main/
├── .github/workflows/ci.yml            # Workflow GitHub Actions CI (JDK 25, mvn clean test)
├── pom.xml                             # Maven Parent (3 module: shared, server, client)
├── README.md                           # Tài liệu dự án
├── class-diagram.md                    # Biểu đồ lớp (Mermaid)
├── protocol.md                         # Tài liệu giao thức Client - Server
├── data/                               # Dữ liệu mẫu ở thư mục gốc (.dat)
│   ├── auctions.dat
│   ├── items.dat
│   └── users.dat
├── shared/                             # Module Dùng chung (Serializable)
│   ├── pom.xml
│   └── src/main/java/com/auction/common/
│       ├── model/                      # Entity, User (Admin, Seller, Bidder), Item
│       │                               # (Electronics, Art, Vehicle, GeneralItem),
│       │                               # Auction, Bid, BidTransaction
│       └── network/                    # Request.java, Response.java
├── server/                             # Module Server (Socket, Nghiệp vụ, Lưu trữ)
│   ├── pom.xml
│   ├── data/                           # Dữ liệu khi chạy từ module server/ (.dat)
│   │   ├── auctions.dat
│   │   ├── bids.dat
│   │   ├── items.dat
│   │   └── users.dat
│   ├── src/main/java/
│   │   ├── DAO/                        # ItemDAO, AuctionDAO, UserDAO, BidTransactionDAO
│   │   │                               # và các lớp cài đặt File*DAOImpl
│   │   ├── service/
│   │   │   ├── ItemService.java        # CRUD sản phẩm/phiên và kiểm tra phân quyền
│   │   │   ├── BidService.java         # Logic đặt giá (ReentrantLock, BidObserver)
│   │   │   └── AuctionScheduler.java   # Hẹn giờ tự động kết thúc phiên
│   │   └── network/
│   │       ├── AuctionServer.java      # Khởi chạy Socket Server tại cổng 8080
│   │       ├── AuctionEventPublisher.java # Interface phát sự kiện Realtime
│   │       ├── ClientHandler.java      # Tiếp nhận kết nối & định tuyến Request tới Command
│   │       ├── ClientManager.java      # Quản lý kết nối Client & broadcast Realtime
│   │       ├── Command.java            # Interface Command
│   │       └── *Command.java           # Login, Register, PlaceBid, Create/Update/DeleteItem,
│   │                                   # ListAuctions, GetAuctionDetail, SubscribeAuction,
│   │                                   # TopUp, GetBalance
│   └── src/test/java/                  # Unit test Server (DAOTest, NetworkAndSchedulerTest,
│                                       # NetworkCommandTest, BidServiceTest, ItemServiceTest)
└── client/                             # Module Giao diện người dùng (JavaFX Client)
    ├── pom.xml                         # Cấu hình javafx-maven-plugin (MainApp)
    ├── AuctionGUI.java                 # Giao diện Swing rời ngoài src/
    ├── src/main/java/com/uet/ltnc/auction/client/
    │   ├── app/                        # Launcher, MainApp, MainLayoutController,
    │   │                               # SceneNavigator, ServiceRegistry, SessionManager, UiHelper
    │   ├── auth/                       # AuthService, AuthValidator, Login/RegisterController
    │   ├── auction/                    # AuctionClientService, AuctionList/DetailController,
    │   │                               # LiveBiddingController (có LineChart biến động giá)
    │   ├── seller/                     # ProductFormValidator, SellerProductService/Controller
    │   ├── model/                      # AuctionItem, AuctionStatus, FormatUtils,
    │   │                               # ItemCategory, Role, User, ValidationResult
    │   ├── network/                    # ClientSocketManager
    │   └── service/                    # ClientModelMapper, I*ClientGateway,
    │                                   # Mock*Gateway/Store, Socket*Gateway/Connection
    ├── src/main/resources/
    │   ├── css/style.css
    │   └── fxml/                       # Các file giao diện FXML (app, auth, auction, seller)
    └── src/test/java/com/uet/ltnc/auction/client/
        ├── service/                    # ClientServiceWorkflowTest, SocketClientConnectionTest
        └── validator/                  # AuthValidatorTest, ProductFormValidatorTest
```

---

## 4. Hướng dẫn chạy Server và Client theo thứ tự

Để hệ thống hoạt động chính xác, vui lòng khởi chạy theo đúng thứ tự sau:

### Bước 1: Khởi chạy Server
1. Mở lớp **`network.AuctionServer`** (module `server`) và chạy phương thức `main()`.
2. Quan sát Console hiển thị thông báo:
   ```text
   Đang khởi động Server Đấu giá...
   Server Đấu giá đã sẵn sàng, đang lắng nghe trên cổng 8080...
   ```
   *(Khi khởi động, Server tự khởi tạo 3 tài khoản mặc định nếu chưa tồn tại: `bidder1`, `seller1`, `admin1` — mật khẩu `123456`, và tự tạo thư mục `data/` khi ghi tệp `.dat` đầu tiên).*

### Bước 2: Khởi chạy Client (JavaFX)
1. Sau khi Server đã sẵn sàng ở cổng `8080`, chạy phương thức `main()` của **`com.uet.ltnc.auction.client.app.MainApp`** (hoặc `com.uet.ltnc.auction.client.app.Launcher`, hoặc lệnh `mvn -pl client javafx:run`).
2. Mặc định Client kết nối `localhost:8080`; có thể tùy chỉnh bằng `-Dauction.host=<host> -Dauction.port=<port>` hoặc chạy độc lập ở chế độ mock bằng `-Dauction.mode=mock`.
3. Có thể khởi chạy đồng thời **nhiều cửa sổ Client** (bật chế độ *Allow multiple instances* trên IntelliJ IDEA) và đăng nhập bằng các tài khoản `Seller` / `Bidder` khác nhau để kiểm tra tính năng đấu giá thời gian thực.

---

## 5. Danh sách chức năng đã hoàn thành

- **Quản lý tài khoản, phân quyền & ví tiền:**
    - Đăng ký (`REGISTER` hỗ trợ `Bidder` và `Seller`), đăng nhập (`LOGIN`) và duy trì trạng thái phiên làm việc (`ClientHandler`) theo từng kết nối Socket.
    - Tự động khởi tạo 3 tài khoản mặc định (`bidder1`, `seller1`, `admin1`, mật khẩu `123456`) nếu chưa có.
    - Kiểm soát
