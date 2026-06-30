1. Phân Tích & Thiết Kế Luồng Nghiệp Vụ
A. Định nghĩa dữ liệu đầu vào / đầu ra
Đầu vào (Input):

userId: Định danh của người dùng đang đăng nhập (để truy vấn lịch sử mua hàng).

productId: Định danh sản phẩm người dùng đang xem hiện tại.

limit: Số lượng sản phẩm gợi ý tối đa cần trả về (Mặc định = 5).

Đầu ra (Output):

Danh sách các sản phẩm gợi ý (Mảng JSON chứa: id, name, price, thumbnailUrl, score).

B. Sơ đồ luồng logic xử lý (ASCII)

[Client] ---> Gửi API request (userId, productId) ---> [Recommendation Service]
                                                                |
    +-----------------------------------------------------------+
    |--> 1. Tra cứu Lịch sử mua hàng (MySQL / MongoDB) 
    |--> 2. Tra cứu Nhóm sản phẩm liên quan (Redis Caching / AI Model)
    |
[Algorithmic Engine] (Kết hợp & Tính điểm ưu tiên - Score)
    |
[Filter Engine] (Loại bỏ sản phẩm đã mua hoặc hết hàng trong kho)
    |
[Client] <--- Trả về mảng JSON (Top 5 sản phẩm có Score cao nhất) <---+

2. Thiết Kế Workflow Prompt (Mega-Prompt)
Prompt:
[Vai trò]: Hãy đóng vai một Chuyên viên phân tích hệ thống (System Analyst) chuyên nghiệp trong các dự án Thương mại điện tử tích hợp Trí tuệ nhân tạo (AI-driven E-commerce).

[Mục tiêu]: Biến đổi yêu cầu thô của khách hàng thành một tài liệu đặc tả module SRS hoàn chỉnh cho chức năng "Gợi ý sản phẩm thông minh" (AI Product Recommendation).

[Ngữ cảnh]: Khách hàng có yêu cầu thô: "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ." Hệ thống đang chạy trên nền tảng Spring Boot, kết hợp MySQL lưu trữ lịch sử và Redis để tăng tốc truy vấn danh mục liên quan.

[Ràng buộc]: Tài liệu đặc tả xuất ra bắt buộc phải bao gồm đầy đủ 3 phần sau:
1. Use Case Description (Mô tả Use Case chi tiết gồm: Tên, Tác nhân, Tiền điều kiện, Luồng chính, Luồng ngoại lệ).
2. Functional Requirements (Các yêu cầu chức năng cụ thể cho hệ thống).
3. Data Dictionary sơ bộ (Từ điển dữ liệu cho API request và response).

[Định dạng]: Trình bày bằng Tiếng Việt, sử dụng cấu trúc Markdown scannable sạch sẽ, đóng gói các phần dữ liệu cấu trúc vào khối mã code block nếu cần.

3. Kiểm Chứng Thực Tế (Text Log Cuộc Hội Thoại)

# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS) - MODULE GỢI Ý SẢN PHẨM THÔNG MINH (AI PRODUCT RECOMMENDATION)

**Dự án:** Hệ thống Thương mại điện tử tích hợp Trí tuệ nhân tạo (AI-driven E-commerce Platform)  
**Tác giả:** System Analyst (Chuyên viên Phân tích Hệ thống)  
**Ngày lập:** 30/06/2026  
**Trạng thái:** Bản thảo Spec (Draft)  
**Công nghệ nền tảng:** Spring Boot, MySQL (Lưu trữ lịch sử), Redis (Caching danh mục & gợi ý liên quan)

---

## 1. MÔ TẢ USE CASE (USE CASE DESCRIPTION)

### 1.1. Sơ đồ Use Case tổng quát (Mô tả ngữ cảnh)
*Khi người dùng truy cập trang chi tiết sản phẩm (Product Detail Page - PDP), hệ thống sẽ tự động gọi dịch vụ AI Recommendation để trả về danh sách các sản phẩm liên quan và phù hợp nhất với sở thích cũng như lịch sử mua sắm của họ.*

### 1.2. Đặc tả chi tiết Use Case: Xem gợi ý sản phẩm thông minh (View Personalized Recommendations)

| Thuộc tính | Nội dung mô tả chi tiết |
| :--- | :--- |
| **Tên Use Case** | Xem gợi ý sản phẩm thông minh (View Personalized Recommendations) |
| **Mã Use Case** | UC-REC-01 |
| **Tác nhân (Actors)** | Người dùng (Khách mua hàng đã đăng nhập / Khách vãng lai), Hệ thống (System) |
| **Mô tả tóm tắt** | Mô tả cách thức hệ thống tự động hiển thị danh sách các sản phẩm gợi ý có liên quan khi người dùng đang xem một sản phẩm cụ thể, kết hợp dữ liệu danh mục sản phẩm và lịch sử mua hàng của chính người dùng đó. |
| **Tiền điều kiện (Preconditions)** | Người dùng đang truy cập vào trang chi tiết của một sản phẩm bất kỳ (PDP). |
| **Hậu điều kiện (Postconditions)** | Giao diện hiển thị danh sách sản phẩm gợi ý phù hợp. Hành vi xem của người dùng đối với các sản phẩm gợi ý này được ghi nhận lại để tối ưu hóa mô hình AI trong tương lai. |

#### **Luồng công việc chính (Main Flow - Basic Flow):**
1. **Người dùng** click vào một sản phẩm để xem thông tin chi tiết (trang PDP của Sản phẩm A).
2. **Hệ thống Frontend** gửi request API `GET /api/v1/recommendations` kèm theo `productId` của Sản phẩm A và Token xác thực người dùng (JWT) nếu đã đăng nhập.
3. **Hệ thống Backend (Spring Boot)** tiếp nhận yêu cầu và phân tích thông tin:
   - Trích xuất `userId` từ JWT (nếu có).
   - Lấy thông tin danh mục của Sản phẩm A.
4. **Hệ thống** kiểm tra trong **Redis Cache** xem đã tồn tại danh sách gợi ý liên quan được tính toán sẵn cho cặp khóa `(userId, productId)` hoặc `(productId)` chưa (Cache-Aside Pattern).
5. **[Kết quả: Cache Hit]** Hệ thống tìm thấy dữ liệu gợi ý hợp lệ trong Redis Cache:
   - Lấy ra danh sách các Product ID được gợi ý.
   - Truy vấn thông tin chi tiết sản phẩm (Tên, Giá, Ảnh, Khuyến mãi) từ MySQL (hoặc Redis Product Cache nếu có) để dựng dữ liệu đầy đủ.
6. **Hệ thống** trả về danh sách sản phẩm gợi ý (tối đa 5-10 sản phẩm) về cho Frontend.
7. **Frontend** render danh mục "Sản phẩm liên quan dành cho bạn" trên trang PDP một cách mượt mà.

#### **Các luồng ngoại lệ (Exception / Alternative Flows):**

*   **Luồng phụ 1a: Người dùng là Khách vãng lai (Chưa đăng nhập / Không có lịch sử mua hàng)**
    1. Tại bước 3, Backend xác định không có thông tin `userId` (hoặc lịch sử mua hàng trống trong cơ sở dữ liệu MySQL).
    2. Hệ thống chuyển sang cơ chế gợi ý phi cá nhân hóa: Truy vấn **Redis** lấy danh sách sản phẩm liên quan bán chạy nhất (Best Sellers) hoặc được xem nhiều nhất (Trending) thuộc cùng danh mục với Sản phẩm A.
    3. Hệ thống trả về danh sách này và tiếp tục từ bước 6 của luồng chính.

*   **Luồng ngoại lệ 2a: Redis Cache gặp sự cố (Redis Connection Timeout / Redis Down)**
    1. Tại bước 4, Backend kết nối tới Redis bị lỗi hoặc quá hạn thời gian phản hồi (timeout > 50ms).
    2. Hệ thống kích hoạt cơ chế **Circuit Breaker** (như Resilience4j).
    3. Hệ thống thực hiện Fallback: Truy vấn trực tiếp từ cơ sở dữ liệu **MySQL** lấy ra top 5 sản phẩm cùng danh mục có lượt đánh giá cao nhất (Rating > 4.0) để làm danh sách gợi ý tạm thời.
    4. Ghi nhận lỗi Redis vào hệ thống Log tập trung để bộ phận vận hành xử lý.
    5. Tiếp tục từ bước 6 của luồng chính.

*   **Luồng ngoại lệ 2b: Hệ thống AI/Tính toán gợi ý trả về danh sách trống (Không có sản phẩm liên quan phù hợp)**
    1. Tại bước 5, dữ liệu lấy ra từ cache hoặc DB không có sản phẩm nào đáp ứng đủ độ tương đồng.
    2. Hệ thống tự động lấy danh sách sản phẩm thuộc danh mục "Hot Deals" (Sản phẩm đang giảm giá mạnh nhất toàn sàn) để hiển thị thay thế, đảm bảo khu vực gợi ý không bị trống giao diện.

---

## 2. YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)

Dưới đây là bảng phân rã các yêu cầu chức năng cụ thể dành cho Module Gợi ý sản phẩm thông minh:

| Mã yêu cầu | Tên chức năng | Mô tả chi tiết yêu cầu hệ thống | Mức độ ưu tiên |
| :--- | :--- | :--- | :--- |
| **FR-REC-001** | Lấy danh sách gợi ý (Recommendation Retrieval) | Hệ thống phải cung cấp API để Frontend lấy ra danh sách sản phẩm gợi ý liên quan dựa trên sản phẩm hiện tại (`productId`) và định danh người dùng (`userId` nếu có). Thời gian phản hồi API (Response Time) phải dưới **100ms** trong điều kiện tải bình thường. | Bắt buộc (High) |
| **FR-REC-002** | Cá nhân hóa theo lịch sử (Personalization Engine) | Hệ thống Spring Boot phải kết hợp dữ liệu lịch sử mua hàng trong **MySQL** (bảng `orders`, `order_items`) của người dùng trong vòng 90 ngày gần nhất để tính toán trọng số quan tâm đối với các danh mục sản phẩm tương ứng. | Bắt buộc (High) |
| **FR-REC-003** | Tối ưu hóa truy vấn qua Cache (Redis Caching) | Để tránh quá tải MySQL khi lượng truy cập lớn: <br>- Lưu danh sách ID gợi ý liên quan của từng sản phẩm vào Redis với TTL = 12 giờ.<br>- Lưu trữ ánh xạ danh mục sản phẩm (Category Mapping) vào Redis với TTL = 24 giờ. | Bắt buộc (High) |
| **FR-REC-004** | Cơ chế tự động Fallback (Graceful Degradation) | Khi Redis hoặc module tính toán AI gặp sự cố, hệ thống phải tự động chuyển sang cơ chế Fallback (lấy sản phẩm bán chạy/đánh giá tốt cùng danh mục trực tiếp từ MySQL) trong vòng dưới 20ms để không ảnh hưởng đến trải nghiệm người dùng xem PDP. | Bắt buộc (High) |
| **FR-REC-005** | Thu thập hành vi click gợi ý (Click-through Tracking) | Hệ thống cần ghi nhận hành vi khi người dùng click vào một sản phẩm từ danh sách gợi ý. Dữ liệu ghi nhận gồm: `userId`, `sourceProductId` (sản phẩm đang xem), `targetProductId` (sản phẩm được gợi ý và click), `timestamp`. Dữ liệu này được lưu trữ bất đồng bộ (Asynchronous) vào MySQL để làm đầu vào tối ưu hóa mô hình AI. | Khuyến nghị (Medium) |
| **FR-REC-006** | Cập nhật Cache thông minh (Cache Eviction & Update) | Khi một sản phẩm thay đổi trạng thái (hết hàng, bị ẩn), hệ thống phải kích hoạt sự kiện (Event Listener) để xóa/cập nhật sản phẩm đó khỏi danh sách gợi ý trong Redis ngay lập tức nhằm tránh gợi ý sản phẩm không thể mua. | Khuyến nghị (Medium) |

---

## 3. TỪ ĐIỂN DỮ LIỆU SƠ BỘ (DATA DICTIONARY)

Dưới đây là đặc tả chi tiết cấu trúc dữ liệu đầu vào (API Request) và đầu ra (API Response) cho API Gợi ý sản phẩm thông minh.

### 3.1. API Request Specification

*   **Endpoint:** `/api/v1/recommendations`
*   **Method:** `GET`
*   **Headers:**
    *   `Authorization`: `Bearer <JWT_TOKEN>` (Chuỗi String, Optional. Dùng để định danh người dùng đã đăng nhập).
*   **Query Parameters:**

| Tên Parameter | Kiểu dữ liệu | Bắt buộc? | Giá trị mặc định | Mô tả & Ràng buộc |
| :--- | :--- | :--- | :--- | :--- |
| `productId` | Long | **Có** | Không | ID của sản phẩm mà người dùng đang xem trên trang PDP. Phải tồn tại trong hệ thống. |
| `limit` | Integer | Không | `5` | Số lượng sản phẩm gợi ý tối đa muốn trả về. Ràng buộc: $1 \le limit \le 20$. |

---

### 3.2. API Response Specification (JSON)

Dữ liệu trả về sẽ có cấu trúc chuẩn của hệ thống, bao gồm các thông tin trạng thái và mảng dữ liệu sản phẩm gợi ý.

#### **Cấu trúc dữ liệu chi tiết của từng trường trong Response:**

| Tên Trường (Field) | Kiểu dữ liệu | Mô tả chi tiết |
| :--- | :--- | :--- |
| `status` | String | Trạng thái của request (`success` hoặc `error`). |
| `code` | Integer | Mã phản hồi HTTP tiêu chuẩn (ví dụ: `200` thành công, `400` lỗi tham số, `500` lỗi hệ thống). |
| `message` | String | Thông điệp mô tả trạng thái (ví dụ: "Retrieve recommendations successfully"). |
| `timestamp` | String | Thời gian phản hồi hệ thống theo định dạng ISO 8601 (`YYYY-MM-DDThh:mm:ssZ`). |
| `data` | Array (Object) | Danh sách các đối tượng sản phẩm được gợi ý. |
| `data[].id` | Long | ID duy nhất của sản phẩm gợi ý. |
| `data[].name` | String | Tên sản phẩm hiển thị. |
| `data[].thumbnailUrl` | String | URL dẫn tới ảnh đại diện của sản phẩm. |
| `data[].price` | BigDecimal | Giá bán hiện tại sau khi đã áp dụng khuyến mãi (đơn vị: VND). |
| `data[].originalPrice` | BigDecimal | Giá gốc của sản phẩm khi chưa giảm giá (đơn vị: VND). |
| `data[].discountPercentage` | Integer | Phần trăm giảm giá thực tế ($0 \le x \le 100$). |
| `data[].rating` | Double | Điểm đánh giá trung bình của sản phẩm từ khách hàng ($0.0 \le rating \le 5.0$). |
| `data[].stockQuantity` | Integer | Số lượng sản phẩm còn lại trong kho để đảm bảo không hiển thị sản phẩm hết hàng. |
| `data[].score` | Double | Điểm số tương đồng / điểm gợi ý được tính toán bởi mô hình AI ($0.0 \le score \le 1.0$), dùng để sắp xếp thứ tự hiển thị. |

#### **Ví dụ Response thành công (Status 200 OK - Cache Hit / Personalized):**
```json
{
  "status": "success",
  "code": 200,
  "message": "Retrieve recommendations successfully",
  "timestamp": "2026-06-30T13:20:00Z",
  "data": [
    {
      "id": 1024,
      "name": "Tai nghe không dây chống ồn Sony WH-1000XM5",
      "thumbnailUrl": "https://cdn.ecommerce.com/products/sony-wh-1000xm5.jpg",
      "price": 6490000.00,
      "originalPrice": 8490000.00,
      "discountPercentage": 24,
      "rating": 4.8,
      "stockQuantity": 15,
      "score": 0.956
    },
    {
      "id": 2048,
      "name": "Loa Bluetooth Di Động JBL Charge 5",
      "thumbnailUrl": "https://cdn.ecommerce.com/products/jbl-charge-5.jpg",
      "price": 3990000.00,
      "originalPrice": 3990000.00,
      "discountPercentage": 0,
      "rating": 4.6,
      "stockQuantity": 8,
      "score": 0.812
    },
    {
      "id": 512,
      "name": "Cáp sạc nhanh USB-C to Lightning Anker PowerLine III",
      "thumbnailUrl": "https://cdn.ecommerce.com/products/anker-cable-c-to-l.jpg",
      "price": 290000.00,
      "originalPrice": 350000.00,
      "discountPercentage": 17,
      "rating": 4.5,
      "stockQuantity": 120,
      "score": 0.754
    }
  ]
}
```

#### **Ví dụ Response lỗi tham số đầu vào (Status 400 Bad Request):**
```json
{
  "status": "error",
  "code": 400,
  "message": "Invalid input parameters: productId must not be null and must be a positive number",
  "timestamp": "2026-06-30T13:21:05Z",
  "data": null
}
```

#### **Ví dụ Response khi hệ thống lỗi và Fallback thành công (Status 200 OK - Fallback to Default Popular):**
*Ghi chú: Trường `message` chỉ ra hệ thống đang chạy ở chế độ fallback nhưng vẫn trả về kết quả để đảm bảo dịch vụ không bị gián đoạn.*
```json
{
  "status": "success",
  "code": 200,
  "message": "Retrieve default popular recommendations (fallback mode enabled)",
  "timestamp": "2026-06-30T13:22:12Z",
  "data": [
    {
      "id": 99,
      "name": "Ốp lưng iPhone 15 Pro Max Silicon MagSafe",
      "thumbnailUrl": "https://cdn.ecommerce.com/products/iphone15-silicon-case.jpg",
      "price": 1290000.00,
      "originalPrice": 1290000.00,
      "discountPercentage": 0,
      "rating": 4.9,
      "stockQuantity": 50,
      "score": 1.000
    }
  ]
}
```
