# PHẦN 2: CÁC YÊU CẦU ĐẶT RA VỚI KIẾN TRÚC

## 2.1. Yêu cầu nghiệp vụ (Business Requirements)

### 2.1.1. Tích hợp liên cơ quan (Cross-Agency Integration)

**Bối cảnh:** Vào cuối thập niên 1990, Estonia có hàng trăm cơ quan chính phủ, mỗi cơ quan vận hành hệ thống thông tin riêng biệt — khác nhau về công nghệ, nền tảng, cơ sở dữ liệu và định dạng dữ liệu. Không có cơ chế trao đổi dữ liệu chuẩn hóa nào tồn tại.

**Phân tích vấn đề Point-to-Point:**

Nếu N hệ thống cần trao đổi dữ liệu với nhau theo mô hình kết nối trực tiếp:
- Số kết nối cần thiết: **N × (N-1) / 2**
- Mỗi kết nối cần: giao thức riêng, xác thực riêng, bảo mật riêng, tài liệu riêng

```
  5 hệ thống (P2P):              5 hệ thống (X-Road):
                                        ┌──────────┐
    A ─── B                      A ────►│          │
    │╲   ╱│                      B ────►│  X-Road  │────► A,B,C,D,E
    │ ╲ ╱ │                      C ────►│  Layer   │
    │  ╳  │                      D ────►│          │
    │ ╱ ╲ │                      E ────►└──────────┘
    │╱   ╲│
    C ─── D ─── E

  10 kết nối riêng biệt          5 kết nối chuẩn hóa
  Mỗi cặp: giao thức khác nhau   Tất cả: cùng giao thức X-Road
```

**Tác động theo quy mô thực tế Estonia:**

| Số hệ thống    | Kết nối P2P cần | Kết nối X-Road cần | Tiết kiệm |
| -------------- | --------------- | ------------------ | --------- |
| 10             | 45              | 10                 | 78%       |
| 50             | 1.225           | 50                 | 96%       |
| 200            | 19.900          | 200                | 99%       |
| 900 (hiện tại) | 404.550         | 900                | 99.8%     |

**Yêu cầu kiến trúc rút ra:**
- Cung cấp lớp trao đổi dữ liệu chung (middleware layer) — mọi hệ thống chỉ cần kết nối một lần.
- Chuẩn hóa giao thức: REST (OpenAPI 3.0) và SOAP (WSDL).
- Chuẩn hóa bảo mật: mọi kết nối đều dùng TLS + chữ ký số.
- Chuẩn hóa định danh: hệ thống identifier INSTANCE/CLASS/MEMBER/SUBSYSTEM.

**So sánh ba mô hình tích hợp:**

| Tiêu chí                | Point-to-Point | ESB tập trung | X-Road (phi tập trung) |
| ----------------------- | -------------- | ------------- | ---------------------- |
| Số kết nối              | N×(N-1)/2      | N             | N                      |
| Điểm lỗi đơn            | Không          | Có (ESB)      | Không                  |
| Bottleneck              | Không          | Có            | Không                  |
| Chuẩn hóa               | Không          | Có            | Có                     |
| Quyền kiểm soát dữ liệu | Phân tán       | Tập trung     | Phân tán               |
| Chi phí vận hành        | Rất cao        | Trung bình    | Thấp                   |
| Khả năng mở rộng        | Kém            | Hạn chế       | Tốt                    |

### 2.1.2. Dịch vụ công trực tuyến toàn diện (Comprehensive e-Services)

**Yêu cầu:**
- Kiến trúc phải hỗ trợ cung cấp dịch vụ công trực tuyến 24/7/365.
- Công dân và doanh nghiệp thực hiện hầu hết thủ tục hành chính mà không cần đến trực tiếp cơ quan nhà nước.
- Hỗ trợ đa kênh: web portal, mobile app, API cho hệ thống bên thứ ba.

**Tiêu chí đánh giá và kết quả thực tế:**

| Tiêu chí                       | Mục tiêu ban đầu | Thực tế đạt được (2024) |
| ------------------------------ | ---------------- | ----------------------- |
| % dịch vụ công trực tuyến      | > 95%            | 99%                     |
| Thời gian khai thuế            | < 30 phút        | 3–5 phút                |
| Thời gian đăng ký doanh nghiệp | < 1 ngày         | 18 phút                 |
| Tính sẵn sàng hệ thống         | 99%              | 99.9% uptime            |
| Số dịch vụ X-Road              | > 1.000          | > 3.000                 |
| Số tổ chức tham gia            | > 500            | > 900                   |

**Yêu cầu kiến trúc rút ra:**
- Kiến trúc phải hỗ trợ tích hợp dữ liệu từ nhiều nguồn trong một giao dịch duy nhất (ví dụ: khai thuế cần dữ liệu từ 3 hệ thống khác nhau).
- Độ trễ thấp: mỗi X-Road request phải hoàn thành trong vài giây.
- Hỗ trợ parallel requests: Consumer có thể gửi nhiều request đồng thời đến nhiều Provider.

### 2.1.3. Nguyên tắc "Một lần duy nhất" (Once-Only Principle)

**Định nghĩa:** Công dân và doanh nghiệp chỉ cần cung cấp thông tin cho nhà nước một lần. Các cơ quan nhà nước tự trao đổi dữ liệu với nhau thay vì yêu cầu người dùng cung cấp lại.

**Mô hình "Nguồn sự thật" (Single Source of Truth):**

```
┌─────────────────────────────────────────────────────────────┐
│              NGUYÊN TẮC ONCE-ONLY TRONG X-ROAD              │
│                                                             │
│  Loại dữ liệu          Nguồn sự thật (Authoritative Source) │
│  ─────────────────────────────────────────────────────────  │
│  Thông tin cá nhân  →  Population Register (RR)             │
│  Thông tin doanh nghiệp → Business Register (ÄR)            │
│  Thu nhập, thuế     →  Tax Board (MTA)                      │
│  Hồ sơ y tế         →  Health Information System (TIS)      │
│  Bất động sản       →  Land Register (KR)                   │
│  Phương tiện        →  Road Administration (Maanteeamet)    │
│                                                             │
│  Các cơ quan khác TRUY VẤN từ nguồn sự thật qua X-Road     │
│  thay vì yêu cầu công dân cung cấp lại                     │
└─────────────────────────────────────────────────────────────┘
```

**Ví dụ thực tế — Khai sinh tự động:**
```
Bệnh viện đăng ký khai sinh
         │
         ▼
    Population Register (RR)
    → Cấp mã số cá nhân (ID code)
         │
         ├──► Health Insurance Fund
         │    → Tự động cấp thẻ bảo hiểm y tế
         │
         ├──► Tax Board (MTA)
         │    → Ghi nhận người phụ thuộc mới
         │    → Điều chỉnh thuế cho cha/mẹ
         │
         └──► Social Insurance Board (SKA)
              → Kích hoạt trợ cấp thai sản/nuôi con

Công dân không cần đến bất kỳ cơ quan nào.
```

**Tác động đo lường được:**
- Tiết kiệm **1.345 năm làm việc/năm** cho toàn xã hội Estonia.
- Giảm **sai sót nhập liệu** do dữ liệu chỉ được nhập một lần tại nguồn.
- Giảm **thời gian xử lý** từ ngày/tuần xuống phút/giây.

**Yêu cầu kiến trúc rút ra:**
- Mỗi loại dữ liệu phải có một hệ thống được chỉ định là nguồn sự thật.
- Kiến trúc phải hỗ trợ truy vấn dữ liệu theo thời gian thực (real-time query), không phải đồng bộ hàng đêm (batch sync).
- Cơ chế phân quyền: cơ quan A chỉ được truy cập dữ liệu từ cơ quan B nếu được cấp phép rõ ràng.

### 2.1.4. Hỗ trợ khu vực tư nhân (Private Sector Participation)

**Yêu cầu:** Kiến trúc không chỉ phục vụ khu vực công mà còn cho phép tổ chức tư nhân tham gia với tư cách thành viên bình đẳng.

**Phân loại thành viên trong X-Road Estonia:**

| Loại thành viên       | Member Class | Ví dụ                               | Vai trò chính       |
| --------------------- | ------------ | ----------------------------------- | ------------------- |
| Cơ quan nhà nước      | GOV          | Bộ Nội vụ, Tax Board                | Provider + Consumer |
| Doanh nghiệp tư nhân  | COM          | SEB Bank, Swedbank, bệnh viện tư    | Consumer            |
| Tổ chức phi lợi nhuận | NGO          | Hiệp hội nghề nghiệp                | Consumer            |
| Tổ chức nước ngoài    | NEE          | Công ty nước ngoài hoạt động tại EE | Consumer            |

**Lợi ích cụ thể cho khu vực tư nhân:**
- **Ngân hàng:** Xác thực KYC tự động qua Population Register + Police — không cần photocopy giấy tờ, giảm thời gian mở tài khoản từ ngày xuống phút.
- **Bảo hiểm:** Truy cập hồ sơ y tế (với sự đồng ý của khách hàng) để xử lý bồi thường nhanh hơn.
- **Bất động sản:** Tra cứu Land Register và Address Register để xác minh thông tin tài sản.
- **Nhà tuyển dụng:** Xác minh bằng cấp, lý lịch tư pháp của ứng viên.

### 2.1.5. Khả năng mở rộng xuyên biên giới (Cross-Border Interoperability)

**Yêu cầu:**
- Hỗ trợ trao đổi dữ liệu xuyên biên giới với các quốc gia khác trong EU và ngoài EU.
- Tuân thủ các tiêu chuẩn EU: eIDAS (chữ ký số), GDPR (bảo vệ dữ liệu).
- Hỗ trợ cơ chế federation giữa các hệ sinh thái X-Road độc lập.

**Cơ chế Federation:**
```
X-Road Estonia (EE)              X-Road Finland (FI)
┌─────────────────┐              ┌─────────────────┐
│ Central Server  │◄────────────►│ Central Server  │
│ (RIA, Estonia)  │  Trao đổi    │ (DVV, Finland)  │
│                 │  cấu hình    │                 │
└────────┬────────┘              └────────┬────────┘
         │                                │
    SS Estonia ◄──── TLS data ────► SS Finland
    (EE member)    exchange         (FI member)
```

**Thực tế triển khai:**
- **Estonia–Finland Federation (2/2018):** Công dân Finland truy cập dịch vụ Estonia và ngược lại.
- **X-Road toàn cầu:** Đã triển khai tại 20+ quốc gia — Iceland, Nhật Bản, Namibia, Quần đảo Faroe, Palestine, Ukraine...
- **Mô hình NIIS:** NIIS (Nordic Institute for Interoperability Solutions) quản lý X-Road như sản phẩm open-source dùng chung cho nhiều quốc gia.



## 2.2. Yêu cầu kỹ thuật (Technical Requirements)

### 2.2.1. Kiến trúc phi tập trung (Decentralized Architecture)

**Yêu cầu chi tiết:**
- Không có điểm lỗi đơn (Single Point of Failure) trong hệ thống trao đổi dữ liệu.
- Mỗi cơ quan duy trì quyền kiểm soát hoàn toàn đối với hệ thống và dữ liệu của mình.
- Dữ liệu trao đổi trực tiếp giữa các bên (peer-to-peer), không qua trung gian lưu trữ tập trung.
- Central Server chỉ cung cấp cấu hình, KHÔNG tham gia vào luồng dữ liệu thực tế.

**Phân tích tác động khi Central Server ngừng hoạt động:**

```
Central Server ngừng hoạt động
         │
         ├── Ảnh hưởng:
         │   ✗ Không thể thêm thành viên mới
         │   ✗ Không thể thay đổi chính sách bảo mật
         │   ✗ Security Server không tải được cấu hình mới
         │
         └── KHÔNG ảnh hưởng (trong 24 giờ):
             ✓ Trao đổi dữ liệu giữa các SS vẫn tiếp tục
             ✓ Dịch vụ công vẫn hoạt động bình thường
             ✓ Giao dịch vẫn được ký số và log đầy đủ
```

**So sánh chi tiết với các mô hình kiến trúc:**

| Tiêu chí                | Mô hình tập trung (ESB)              | Mô hình X-Road (phi tập trung)                 |
| ----------------------- | ------------------------------------ | ---------------------------------------------- |
| Điểm lỗi đơn            | Có — ESB ngừng = toàn bộ ngừng       | Không — SS giao tiếp trực tiếp                 |
| Quyền kiểm soát dữ liệu | Tập trung tại hub                    | Phân tán — mỗi cơ quan tự quản                 |
| Bottleneck hiệu suất    | Có — tất cả qua hub                  | Không — tải phân tán tự nhiên                  |
| Khả năng mở rộng        | Hạn chế bởi capacity của hub         | Tuyến tính — thêm SS không ảnh hưởng SS khác   |
| Rủi ro bảo mật          | Cao — một điểm bị tấn công = toàn bộ | Thấp — tấn công một SS không ảnh hưởng SS khác |
| Chủ quyền dữ liệu       | Dữ liệu đi qua hub trung gian        | Dữ liệu chỉ đi giữa hai bên liên quan          |
| Chi phí vận hành hub    | Cao — hub phải xử lý toàn bộ traffic | Thấp — Central Server chỉ phân phối config     |

### 2.2.2. Khả năng tương tác (Interoperability)

**Yêu cầu:** Kiến trúc phải tương thích với hệ thống đa dạng về công nghệ, ngôn ngữ lập trình, nền tảng và thời đại (legacy lẫn hiện đại).

**Interoperability Stack trong X-Road:**

```
┌─────────────────────────────────────────────────────┐
│  Tầng Ứng dụng (Application Layer)                  │
│  Bất kỳ ngôn ngữ: Java, Python, .NET, PHP, Go...    │
│  Bất kỳ framework: Spring, Django, Rails...          │
├─────────────────────────────────────────────────────┤
│  Tầng Giao thức (Protocol Layer)                    │
│  REST: HTTP/HTTPS + JSON/XML + OpenAPI 3.0          │
│  SOAP: HTTP + XML + WSDL                            │
├─────────────────────────────────────────────────────┤
│  Tầng X-Road (X-Road Layer)                         │
│  X-Road Message Protocol (REST / SOAP)              │
│  X-Road Identifier Scheme                           │
│  X-Road Metadata Protocol (Service Discovery)       │
├─────────────────────────────────────────────────────┤
│  Tầng Bảo mật (Security Layer)                      │
│  TLS 1.2/1.3 + mTLS + Digital Signature            │
│  PKI (CA) + OCSP + TSA (RFC 3161)                   │
├─────────────────────────────────────────────────────┤
│  Tầng Mạng (Network Layer)                          │
│  TCP/IP — Internet tiêu chuẩn                       │
└─────────────────────────────────────────────────────┘
```

**Điểm then chốt:** Information System chỉ cần tương tác với tầng Giao thức (REST/SOAP). Tầng X-Road và Bảo mật được Security Server xử lý hoàn toàn trong suốt.

**Yêu cầu cụ thể:**
- REST API hiện có: công bố nguyên trạng (as-is), không cần thay đổi code.
- SOAP service: cần thêm X-Road SOAP header, nhưng logic nghiệp vụ không đổi.
- Mô tả dịch vụ tự động: REST dùng OpenAPI 3.0, SOAP dùng WSDL — khám phá qua Metadata Protocol.
- Hỗ trợ đa ngôn ngữ: X-Road client library có sẵn cho Java, Python, .NET, Go.

### 2.2.3. Khả năng mở rộng (Scalability)

**Yêu cầu:** Xử lý hàng tỷ giao dịch/năm và tăng trưởng không giới hạn về số thành viên.

**Tại sao X-Road scale tốt — phân tích kỹ thuật:**

```
Mô hình ESB tập trung:
  Traffic = Tổng tất cả giao dịch → đi qua 1 điểm
  Khi traffic tăng 2x → ESB phải scale 2x
  Chi phí scale: tuyến tính với tổng traffic

Mô hình X-Road phi tập trung:
  Traffic = Phân tán giữa các cặp SS
  Khi thêm 1 tổ chức mới → chỉ SS của tổ chức đó chịu tải thêm
  Central Server: chỉ phân phối config (traffic rất nhỏ)
  Chi phí scale: tuyến tính với số tổ chức, không phải tổng traffic
```

**Số liệu thực tế Estonia:**

| Năm  | Số giao dịch/năm | Số thành viên | Ghi chú                 |
| ---- | ---------------- | ------------- | ----------------------- |
| 2010 | ~200 triệu       | ~400          | Giai đoạn tăng trưởng   |
| 2015 | ~800 triệu       | ~600          | Mở rộng khu vực tư nhân |
| 2020 | ~1,5 tỷ          | ~800          | COVID thúc đẩy số hóa   |
| 2024 | ~2,2 tỷ          | ~900          | Ổn định, tiếp tục tăng  |

**Cơ chế Batch Time-Stamping — giải pháp scalability cho TSA:**
- Không có batch: 2,2 tỷ giao dịch/năm = 2,2 tỷ request đến TSA.
- Có batch: ~900 Security Server × tần suất batch = vài triệu request/năm.
- Giảm tải TSA **hơn 1.000 lần** so với timestamp từng giao dịch.

### 2.2.4. Tính sẵn sàng cao (High Availability)

**Yêu cầu:** Hệ thống phải hoạt động 24/7 với uptime ≥ 99.9% (tương đương < 9 giờ downtime/năm).

**Các cơ chế HA trong X-Road:**

```
┌─────────────────────────────────────────────────────────────┐
│              CÁC LỚP HIGH AVAILABILITY                      │
│                                                             │
│  Lớp 1: Caching cấu hình tại Security Server               │
│  → SS lưu Global Config cục bộ                             │
│  → Hoạt động bình thường tối đa 24h khi Central Server down│
│                                                             │
│  Lớp 2: Configuration Proxy (tùy chọn)                     │
│  → Nguồn cấu hình dự phòng                                 │
│  → SS có thể fallback về Proxy khi Central Server down     │
│                                                             │
│  Lớp 3: Security Server Clustering                         │
│  Active-Passive: SS chính + SS dự phòng                    │
│  Active-Active: nhiều SS node dùng chung DB                │
│                                                             │
│  Lớp 4: Phi tập trung tự nhiên                             │
│  → Lỗi tại SS của tổ chức A không ảnh hưởng tổ chức B     │
│  → Không có điểm lỗi đơn trong data exchange              │
└─────────────────────────────────────────────────────────────┘
```

**Phân tích SLA theo từng thành phần:**

| Thành phần                  | Nếu ngừng hoạt động              | Tác động | Thời gian chịu đựng   |
| --------------------------- | -------------------------------- | -------- | --------------------- |
| Central Server              | Không thể thêm thành viên mới    | Thấp     | 24 giờ (config cache) |
| Configuration Proxy         | SS tải config trực tiếp từ CS    | Rất thấp | Không giới hạn        |
| Security Server (1 tổ chức) | Tổ chức đó không trao đổi được   | Cục bộ   | Ngay lập tức          |
| CA / OCSP                   | SS dùng OCSP cache               | Thấp     | Vài giờ (cache TTL)   |
| TSA                         | Timestamp bị trì hoãn, không mất | Thấp     | Vài giờ               |

## 2.3. Yêu cầu bảo mật (Security Requirements)

### 2.3.1. Mô hình mối đe dọa (Threat Model)

Trước khi thiết kế kiến trúc bảo mật, Estonia xác định các mối đe dọa cụ thể cần phòng chống:

| Mối đe dọa            | Mô tả                                               | Cơ chế X-Road phòng chống           |
| --------------------- | --------------------------------------------------- | ----------------------------------- |
| Giả mạo tổ chức       | Kẻ tấn công giả danh Tax Board để truy vấn dữ liệu  | Signing Certificate + CA tin cậy    |
| Nghe lén kênh truyền  | Đọc dữ liệu trên đường truyền Internet              | TLS 1.2/1.3 mã hóa toàn bộ          |
| Man-in-the-middle     | Chặn và sửa đổi thông điệp                          | mTLS + chữ ký số trên nội dung      |
| Phủ nhận giao dịch    | Tổ chức phủ nhận đã gửi/nhận dữ liệu                | Chữ ký số + TSA timestamp           |
| Truy cập trái phép    | Tổ chức A truy cập dịch vụ của B mà không được phép | ACL tại Service Provider            |
| Chứng chỉ bị thu hồi  | Dùng chứng chỉ đã bị thu hồi để xác thực            | OCSP kiểm tra real-time             |
| Tấn công replay       | Gửi lại thông điệp cũ đã ký                         | X-Road-Id UUID duy nhất mỗi request |
| Xóa bằng chứng        | Xóa log để che giấu hành vi                         | Logging đối xứng cả hai phía + TSA  |
| Tấn công vào cấu hình | Giả mạo Global Configuration                        | Configuration Anchor + chữ ký số    |

### 2.3.2. Xác thực và ủy quyền (Authentication & Authorization)

**Xác thực hai tầng:**

```
Tầng 1 — Xác thực Security Server (Infrastructure level):
  Security Server A ──[Auth Cert]──► Security Server B
  → Chứng minh: "Tôi là Security Server hợp lệ của tổ chức X"
  → Cơ chế: TLS mutual authentication (mTLS)
  → Chứng chỉ: Authentication Certificate do CA tin cậy cấp

Tầng 2 — Xác thực tổ chức (Organization level):
  Thông điệp ──[Signing Cert]──► Bên nhận
  → Chứng minh: "Thông điệp này được gửi bởi tổ chức Y"
  → Cơ chế: Chữ ký số RSA/ECDSA trên nội dung thông điệp
  → Chứng chỉ: Signing Certificate do CA tin cậy cấp
```

**Ủy quyền (Authorization) — Mô hình phân quyền:**
- Công bố dịch vụ trên X-Road **KHÔNG** tự động cấp quyền truy cập.
- Service Provider phải chủ động thêm từng Consumer vào ACL.
- Quyền truy cập được kiểm tra tại Security Server Provider trước khi chuyển tiếp đến IS.
- Granularity: cấp quyền theo từng dịch vụ cụ thể, không phải toàn bộ subsystem.

### 2.3.3. Bảo vệ dữ liệu truyền tải (Data in Transit)

**Hai lớp bảo vệ độc lập:**

```
Lớp 1: TLS (Transport Layer Security)
  Bảo vệ: Kênh truyền giữa hai Security Server
  Phạm vi: Mã hóa toàn bộ dữ liệu trên đường truyền
  Cơ chế: TLS 1.2/1.3 + mTLS (cả hai SS xác thực nhau)
  Nếu bị phá vỡ: Kẻ tấn công vẫn không đọc được nội dung
                  vì còn lớp chữ ký số bên dưới

Lớp 2: Chữ ký số (Digital Signature)
  Bảo vệ: Nội dung thông điệp (message body)
  Phạm vi: Xác thực nguồn gốc + toàn vẹn nội dung
  Cơ chế: RSA 2048+ hoặc ECDSA, hash SHA-256/SHA-512
  Nếu bị phá vỡ: Kẻ tấn công vẫn không thể giả mạo
                  vì không có private key của tổ chức
```

| Cơ chế         | Bảo vệ chống                  | Phạm vi                  |
| -------------- | ----------------------------- | ------------------------ |
| TLS 1.2/1.3    | Nghe lén, MITM kênh truyền    | Giữa hai Security Server |
| mTLS           | Security Server giả mạo       | Xác thực hạ tầng         |
| Chữ ký số      | Giả mạo tổ chức, sửa nội dung | Nội dung thông điệp      |
| OCSP           | Chứng chỉ bị thu hồi          | Mọi kết nối              |
| X-Road-Id UUID | Replay attack                 | Mỗi request              |

### 2.3.4. Chống chối bỏ (Non-repudiation)

**Cơ chế đảm bảo non-repudiation đầy đủ:**

```
Bằng chứng giao dịch = Chữ ký số + Dấu thời gian TSA + Message Log

Chữ ký số:
  → Chứng minh: tổ chức X đã ký và gửi thông điệp này
  → Không thể phủ nhận: chỉ tổ chức X có private key

Dấu thời gian TSA (RFC 3161):
  → Chứng minh: thông điệp tồn tại tại thời điểm T
  → Không thể làm giả: TSA là bên thứ ba độc lập

Message Log (logging đối xứng):
  → Cả Consumer SS và Provider SS đều lưu log
  → Không thể xóa một phía: bên kia vẫn còn bằng chứng
  → Log được bảo vệ bởi TSA timestamp
```

**Giá trị pháp lý:** Kết hợp ba yếu tố trên tạo ra bằng chứng giao dịch có giá trị pháp lý theo Luật Giao dịch điện tử Estonia và eIDAS của EU.

### 2.3.5. Tính toàn vẹn dữ liệu (Data Integrity)

**Hai tầng bảo vệ toàn vẹn:**

- **Tầng giao dịch:** Chữ ký số SHA-256/SHA-512 đảm bảo nội dung không bị thay đổi trong quá trình truyền.
- **Tầng lưu trữ dài hạn:** Blockchain KSI (Keyless Signature Infrastructure) — công nghệ do Guardtime (Estonia) phát triển:
  - Hash của dữ liệu được neo vào blockchain KSI.
  - Không cần giữ bí mật khóa (keyless) — bảo vệ ngay cả khi khóa mã hóa bị lộ trong tương lai.
  - Chứng minh dữ liệu không bị thay đổi kể từ thời điểm tạo.

## 2.4. Yêu cầu pháp lý và quản trị (Legal & Governance)

### 2.4.1. Tuân thủ bảo vệ dữ liệu cá nhân (GDPR)

**Yêu cầu GDPR áp dụng cho X-Road:**

| Nguyên tắc GDPR                         | Cách X-Road đáp ứng                                                  |
| --------------------------------------- | -------------------------------------------------------------------- |
| Lawfulness (Hợp pháp)                   | Mỗi truy vấn phải có cơ sở pháp lý rõ ràng (luật, hợp đồng, đồng ý)  |
| Purpose limitation (Giới hạn mục đích)  | ACL kiểm soát: tổ chức A chỉ truy cập dữ liệu cho mục đích được phép |
| Data minimisation (Tối thiểu hóa)       | Provider chỉ trả dữ liệu cần thiết, không trả toàn bộ hồ sơ          |
| Accountability (Trách nhiệm giải trình) | Message log + TSA = bằng chứng ai truy cập gì, khi nào               |
| Right of access (Quyền truy cập)        | Data Tracker: công dân xem lịch sử truy cập dữ liệu của mình         |

### 2.4.2. Khung pháp lý chữ ký số (eIDAS)

- Chữ ký số Estonia tuân thủ **eIDAS Regulation (EU) 910/2014**.
- Được công nhận pháp lý trong toàn bộ 27 quốc gia EU.
- Chữ ký số có giá trị tương đương chữ ký tay theo Luật Giao dịch điện tử Estonia (2000).
- Hỗ trợ ba cấp độ chữ ký theo eIDAS: Simple, Advanced, Qualified.

### 2.4.3. Mô hình quản trị phân tán (Distributed Governance)

```
┌─────────────────────────────────────────────────────────────┐
│                  MÔ HÌNH QUẢN TRỊ X-ROAD                    │
│                                                             │
│  X-Road Operator (RIA — Riigi Infosüsteemi Amet)            │
│  ├── Vận hành Central Server                                │
│  ├── Quản lý chính sách bảo mật toàn hệ sinh thái          │
│  ├── Phê duyệt thành viên mới                               │
│  ├── Quản lý danh sách CA và TSA tin cậy                    │
│  └── Phát hành Configuration Anchor                         │
│                                                             │
│  Tổ chức thành viên (900+ tổ chức)                          │
│  ├── Tự quản lý Security Server                             │
│  ├── Tự quản lý dữ liệu và dịch vụ                         │
│  ├── Tự quyết định ai được truy cập dịch vụ (ACL)          │
│  └── Chịu trách nhiệm pháp lý về dữ liệu của mình          │
│                                                             │
│  CA (Certification Authority)                               │
│  ├── Cấp Authentication Certificate cho Security Server     │
│  └── Cấp Signing Certificate cho tổ chức thành viên        │
│                                                             │
│  TSA (Time-Stamping Authority)                              │
│  └── Cung cấp dịch vụ đóng dấu thời gian RFC 3161          │
└─────────────────────────────────────────────────────────────┘
```

**Nguyên tắc quản trị then chốt:** Mỗi tổ chức có chủ quyền hoàn toàn đối với dữ liệu và dịch vụ của mình. X-Road Operator chỉ quản lý hạ tầng tin cậy chung, không can thiệp vào nội dung trao đổi.

## 2.5. Tổng hợp và ma trận yêu cầu

| Nhóm yêu cầu | Yêu cầu cụ thể            | Giải pháp kiến trúc                        | Mức độ ưu tiên |
| ------------ | ------------------------- | ------------------------------------------ | -------------- |
| Nghiệp vụ    | Tích hợp liên cơ quan     | Security Server + X-Road Layer             | Cao            |
| Nghiệp vụ    | Once-Only Principle       | Authoritative source + real-time query     | Cao            |
| Nghiệp vụ    | Khu vực tư nhân tham gia  | Member Class COM + ACL                     | Trung bình     |
| Nghiệp vụ    | Cross-border              | Federation mechanism                       | Trung bình     |
| Kỹ thuật     | Phi tập trung, không SPOF | Peer-to-peer SS, Central Server chỉ config | Rất cao        |
| Kỹ thuật     | Interoperability          | REST + SOAP + OpenAPI + WSDL               | Cao            |
| Kỹ thuật     | Scalability               | P2P topology + batch timestamping          | Cao            |
| Kỹ thuật     | High Availability         | Config cache + SS clustering               | Cao            |
| Bảo mật      | Xác thực tổ chức          | PKI: Auth Cert + Signing Cert              | Rất cao        |
| Bảo mật      | Mã hóa kênh truyền        | TLS 1.2/1.3 + mTLS                         | Rất cao        |
| Bảo mật      | Non-repudiation           | Chữ ký số + TSA + Message Log              | Rất cao        |
| Bảo mật      | Toàn vẹn dữ liệu          | SHA-256/512 + KSI Blockchain               | Cao            |
| Pháp lý      | Bảo vệ dữ liệu cá nhân    | GDPR compliance + Data Tracker             | Rất cao        |
| Pháp lý      | Chữ ký số hợp lệ          | eIDAS compliance                           | Cao            |
| Pháp lý      | Quản trị rõ ràng          | Distributed governance model               | Cao            |