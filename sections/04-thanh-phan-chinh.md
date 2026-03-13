# PHẦN 4: CÁC THÀNH PHẦN CHÍNH VÀ DIỄN GIẢI

## 4.1. Central Server (Máy chủ Trung tâm)

### Vai trò
Central Server là thành phần quản trị trung tâm của hệ sinh thái X-Road, chịu trách nhiệm duy trì thông tin cấu hình toàn cục.

### Chức năng chi tiết

| Chức năng                | Mô tả chi tiết                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------ |
| Member Registry          | Lưu trữ danh sách tất cả tổ chức tham gia X-Road, Security Server của họ, và các subsystem |
| Security Policy          | Duy trì danh sách CA và TSA tin cậy, các tham số bảo mật                                   |
| Global Configuration     | Tổng hợp và phân phối cấu hình cho tất cả Security Server qua HTTP                         |
| Configuration Parameters | Quản lý tham số kỹ thuật chung: thời gian hết hạn cấu hình, URL của OCSP responder...      |
| Management Services      | Cung cấp API để đăng ký thành viên, Security Server, chứng chỉ                             |

### Kiến trúc nội bộ Central Server

```
┌──────────────────────────────────────────────────────────┐
│                     CENTRAL SERVER                       │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │              xroad-center (core service)           │  │
│  │                                                    │  │
│  │  ┌──────────────────┐  ┌────────────────────────┐  │  │
│  │  │  Member Registry │  │  Configuration Signer  │  │  │
│  │  │  - Members       │  │  - Ký số gói cấu hình  │  │  │
│  │  │  - Subsystems    │  │  - Quản lý signing key │  │  │
│  │  │  - Security SS   │  └────────────────────────┘  │  │
│  │  └──────────────────┘                              │  │
│  │                                                    │  │
│  │  ┌──────────────────┐  ┌────────────────────────┐  │  │
│  │  │  Trust Services  │  │  Configuration Source  │  │  │
│  │  │  - Trusted CAs   │  │  - HTTP endpoint       │  │  │
│  │  │  - Trusted TSAs  │  │  - Publish config      │  │  │
│  │  │  - OCSP URLs     │  └────────────────────────┘  │  │
│  │  └──────────────────┘                              │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │         xroad-center-ui (Web Admin Interface)      │  │
│  │  Quản lý thành viên, CA, TSA, cấu hình hệ thống   │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

### Quy trình đăng ký thành viên mới

```
Tổ chức mới                  X-Road Operator              Central Server
     │                            │                             │
     │  1. Nộp đơn đăng ký        │                             │
     │──────────────────────────► │                             │
     │                            │  2. Xét duyệt + tạo member │
     │                            │────────────────────────────►│
     │                            │                             │ 3. Cập nhật
     │                            │                             │    Member Registry
     │  4. Nhận Member ID         │                             │
     │◄────────────────────────── │                             │
     │                            │                             │
     │  5. Cài đặt Security Server│                             │
     │  6. Tạo Auth Key + CSR     │                             │
     │  7. Gửi CSR đến CA         │                             │
     │  8. Nhận Auth Certificate  │                             │
     │  9. Đăng ký SS với CS      │                             │
     │──────────────────────────────────────────────────────── ►│
     │                            │ 10. Operator phê duyệt SS  │
     │                            │────────────────────────────►│
     │                            │                             │ 11. SS xuất hiện
     │                            │                             │     trong Global Config
     │  12. SS sẵn sàng hoạt động │                             │
```

### Quản lý CA và TSA tin cậy

Central Server là nơi duy nhất quyết định CA và TSA nào được tin cậy trong hệ sinh thái:

| Thao tác          | Tác động                                                                    |
| ----------------- | --------------------------------------------------------------------------- |
| Thêm CA mới       | Chứng chỉ do CA này cấp được chấp nhận trong toàn hệ sinh thái              |
| Xóa CA            | Chứng chỉ do CA này cấp bị từ chối ngay khi Security Server cập nhật config |
| Thêm TSA mới      | Security Server có thể gửi timestamp request đến TSA này                    |
| Cập nhật OCSP URL | Security Server dùng URL mới để kiểm tra trạng thái chứng chỉ               |

### Đặc điểm kỹ thuật quan trọng

- **KHÔNG tham gia vào luồng dữ liệu:** Central Server chỉ cung cấp cấu hình. Khi hai Security Server trao đổi dữ liệu, Central Server không liên quan.
- **Không phải SPOF cho data exchange:** Nếu Central Server ngừng hoạt động, các Security Server vẫn tiếp tục trao đổi dữ liệu bình thường (miễn là bản sao cấu hình cục bộ còn hiệu lực, tối đa 24 giờ).
- **Là SPOF cho quản trị:** Không thể thêm thành viên mới hoặc thay đổi chính sách khi Central Server ngừng hoạt động.
- **Vận hành bởi X-Road Operator:** Tại Estonia là RIA (Riigi Infosüsteemi Amet - Cơ quan Hệ thống Thông tin Nhà nước).

### Cấu trúc Global Configuration

```
Global Configuration (ký số bởi Configuration Signing Key)
├── Shared Parameters (công khai)
│   ├── List of X-Road Members + Security Servers
│   ├── List of Trusted CAs (kèm OCSP URLs)
│   ├── List of Trusted TSAs (kèm TSA URLs)
│   └── Configuration Expiry Time (mặc định: 24 giờ)
├── Private Parameters (nội bộ)
│   ├── Management Service Provider
│   └── Configuration Anchor (cho federation)
└── Federation Partners (nếu có)
    ├── Partner Instance Identifier
    └── Partner Configuration Anchor
```

## 4.2. Configuration Proxy (Proxy Cấu hình)

### Vai trò
Thành phần tùy chọn (optional), hoạt động như proxy để phân phối cấu hình toàn cục từ Central Server đến các Security Server.

### Chức năng và lợi ích

| Chức năng                                  | Lợi ích                                  |
| ------------------------------------------ | ---------------------------------------- |
| Tải cấu hình từ Central Server             | Giảm tải cho Central Server              |
| Phân phối lại cấu hình đến Security Server | Tạo nguồn cấu hình bổ sung (redundancy)  |
| Cache cấu hình cục bộ                      | Tăng fault tolerance                     |
| Hỗ trợ multi-region                        | Phân phối cấu hình gần hơn về mặt địa lý |

### So sánh triển khai có/không có Configuration Proxy

```
Không có Configuration Proxy:
                                    ┌── SS-001
                                    ├── SS-002
Central Server ─────────────────────┼── SS-003
(1 nguồn duy nhất)                  ├── ...
                                    └── SS-N
→ Central Server phải phục vụ N request mỗi chu kỳ

Có Configuration Proxy:
                    ┌── Config Proxy A ──┬── SS-001
                    │   (Region Bắc)     ├── SS-002
Central Server ─────┤                   └── SS-003
                    │
                    └── Config Proxy B ──┬── SS-004
                        (Region Nam)     ├── SS-005
                                         └── SS-006
→ Central Server chỉ phục vụ 2 request, Proxy phục vụ N request
```

### Cơ chế hoạt động

1. Configuration Proxy tải Global Configuration từ Central Server theo chu kỳ.
2. Lưu bản sao cục bộ (cache).
3. Publish lại qua HTTP endpoint riêng của Proxy.
4. Security Server được cấu hình trỏ đến Proxy thay vì Central Server trực tiếp.
5. Nếu Proxy không khả dụng, Security Server có thể fallback về Central Server.

### Khi nào cần Configuration Proxy?
- Hệ sinh thái có nhiều Security Server (hàng trăm+).
- Cần tăng tính sẵn sàng (HA) cho việc phân phối cấu hình.
- Triển khai đa vùng địa lý (multi-region).
- Muốn giảm tải cho Central Server.
- Môi trường mạng hạn chế: Security Server không thể kết nối trực tiếp đến Central Server.

## 4.3. Security Server (Máy chủ Bảo mật)

### Vai trò
Security Server là thành phần cốt lõi nhất, đóng vai trò điểm truy cập (entry point) vào X-Road cho mọi tổ chức. Mọi dữ liệu vào/ra X-Road đều đi qua Security Server.

### Chức năng chi tiết

#### a) Quản lý khóa và chứng chỉ

```
Security Server
├── Authentication Key (gán cho Server)
│   ├── Dùng để thiết lập kênh TLS với Security Server khác
│   ├── Chứng chỉ do CA tin cậy cấp
│   └── Xác thực danh tính của Security Server
│
└── Signing Key (gán cho mỗi Client/Tổ chức)
    ├── Dùng để ký số thông điệp trao đổi
    ├── Chứng chỉ do CA tin cậy cấp
    └── Xác thực danh tính của tổ chức gửi
```

#### b) Bảo mật truyền thông
- Mã hóa TLS cho mọi dữ liệu truyền qua Internet.
- Ký số mọi thông điệp gửi đi bằng Signing Key của tổ chức.
- Xác minh chữ ký số của mọi thông điệp nhận được.
- Kiểm tra hiệu lực chứng chỉ qua OCSP trước khi chấp nhận kết nối.

#### c) Ghi nhật ký và đóng dấu thời gian
- Ghi nhật ký tất cả giao dịch (request + response).
- Đóng dấu thời gian theo cơ chế **batch time-stamping** (gom nhiều thông điệp, đóng dấu theo lô).
- Lưu trữ bằng chứng giao dịch cục bộ (message log).

#### d) Caching cấu hình
- Tải và lưu cục bộ Global Configuration từ Central Server.
- Tải và cache thông tin OCSP từ CA.
- Tiếp tục hoạt động khi mất kết nối với Central Server (miễn cấu hình còn hiệu lực).

#### e) Cân bằng tải

| Loại                    | Mô tả                              | Cung cấp          |
| ----------------------- | ---------------------------------- | ----------------- |
| Internal load balancer  | Tích hợp sẵn trong Security Server | High Availability |
| External load balancing | Sử dụng load balancer bên ngoài    | HA + Scalability  |

#### f) Multi-tenancy
- Một Security Server phục vụ nhiều tổ chức.
- **Server Owner:** Tổ chức quản lý Security Server.
- **Security Server Clients:** Các tổ chức được lưu trữ trên Security Server đó.
- Giảm chi phí: tổ chức nhỏ không cần đầu tư Security Server riêng.

### Cấu hình cổng mạng (Network Ports)

Security Server sử dụng các cổng mạng với mục đích riêng biệt:

```
┌─────────────────────────────────────────────────────────────┐
│                    SECURITY SERVER                          │
│                                                             │
│  Mạng nội bộ (Internal Network)                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Port 80/443  ← Information System (REST/SOAP)       │   │
│  │  Port 4000    ← Admin Web UI (HTTPS)                 │   │
│  │  Port 4002    ← Management REST API                  │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                             │
│  Mạng bên ngoài (External Network / Internet)               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Port 5500    ← Kết nối từ Security Server khác      │   │
│  │               (X-Road message exchange, mTLS)        │   │
│  │  Port 5577    ← OCSP response upload                 │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                             │
│  Kết nối ra ngoài (Outbound)                                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  → Central Server (HTTP, port 80): tải Global Config │   │
│  │  → OCSP Responder (HTTP): kiểm tra chứng chỉ        │   │
│  │  → TSA (HTTP/HTTPS): gửi timestamp request          │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Quy trình đăng ký Security Server vào hệ sinh thái

```
Bước 1: Cài đặt phần mềm Security Server (Ubuntu/RHEL)
Bước 2: Upload Configuration Anchor (file XML từ X-Road Operator)
Bước 3: Tạo Authentication Key + gửi CSR đến CA
Bước 4: Nhận Authentication Certificate từ CA, import vào SS
Bước 5: Đăng ký SS với Central Server (gửi auth cert)
Bước 6: X-Road Operator phê duyệt đăng ký trên Central Server
Bước 7: SS xuất hiện trong Global Configuration
Bước 8: Thêm tổ chức (client) vào SS, tạo Signing Key
Bước 9: Gửi CSR Signing Key đến CA, nhận Signing Certificate
Bước 10: SS sẵn sàng trao đổi dữ liệu
```

### High Availability (HA) cho Security Server

X-Road hỗ trợ hai mô hình HA:

**Mô hình Active-Passive (Internal HA):**
```
                    ┌─────────────────┐
Load Balancer ─────►│  SS Primary     │ (Active)
                    └─────────────────┘
                           │ Sync
                    ┌─────────────────┐
                    │  SS Secondary   │ (Passive/Standby)
                    └─────────────────┘
```

**Mô hình Active-Active (External HA):**
```
                    ┌─────────────────┐
                    │  SS Node 1      │◄─┐
Load Balancer ─────►│                 │  │ Shared
                    └─────────────────┘  │ Database
                    ┌─────────────────┐  │ (PostgreSQL)
                    │  SS Node 2      │◄─┘
Load Balancer ─────►│                 │
                    └─────────────────┘
```

Cả hai node dùng chung database PostgreSQL và shared filesystem cho message log.


## 4.4. Information System (Hệ thống Thông tin)

### Vai trò
Là các hệ thống nghiệp vụ thực tế của tổ chức, sản xuất và/hoặc tiêu thụ dịch vụ qua X-Road. Information System không cần biết về cơ chế bảo mật của X-Road — Security Server xử lý toàn bộ.

### Phân loại chi tiết

#### a) Service Consumer (Bên tiêu thụ dịch vụ)
- Gửi yêu cầu truy vấn dữ liệu đến các dịch vụ trên X-Road.
- Sử dụng Security Server như điểm truy cập duy nhất đến tất cả dịch vụ.
- Khám phá thành viên và dịch vụ khả dụng qua X-Road Metadata Protocol.
- Tải mô tả dịch vụ (OpenAPI3/WSDL) qua Metadata Protocol.

#### b) Service Provider (Bên cung cấp dịch vụ)
- Triển khai dịch vụ REST và/hoặc SOAP, công bố trên X-Road.
- **REST services:** Có thể công bố nguyên trạng (as-is), không cần thay đổi code.
- **SOAP services:** Phải tuân thủ X-Road Message Protocol for SOAP.
- Mô tả dịch vụ: REST dùng OpenAPI3, SOAP dùng WSDL.
- Tự quản lý quyền truy cập: quyết định ai được phép sử dụng dịch vụ.

### Luồng tích hợp Information System với Security Server

```
┌──────────────────────────────────────────────────────────────┐
│                   PHÍA SERVICE CONSUMER                      │
│                                                              │
│  Information System (Consumer)                               │
│       │                                                      │
│       │  REST: GET http://security-server/r1/...             │
│       │  Header: X-Road-Client, X-Road-Service, X-Road-Id   │
│       ▼                                                      │
│  Security Server (Consumer Side)                             │
│       │  → Ký số, mã hóa TLS, gửi đến SS Provider           │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│                   PHÍA SERVICE PROVIDER                      │
│                                                              │
│  Security Server (Provider Side)                             │
│       │  → Xác minh chữ ký, kiểm tra quyền truy cập         │
│       │                                                      │
│       │  Chuyển tiếp request đến IS (loại bỏ X-Road headers) │
│       ▼                                                      │
│  Information System (Provider)                               │
│       │  Nhận request như REST/SOAP thông thường             │
│       │  Xử lý nghiệp vụ, trả response                      │
│       ▼                                                      │
│  Security Server (Provider Side)                             │
│       │  → Ký số response, gửi lại qua TLS                  │
└──────────────────────────────────────────────────────────────┘
```

**Điểm quan trọng:** Information System không cần thay đổi code để tích hợp X-Road (với REST). Security Server hoạt động như một reverse proxy trong suốt.

### Quản lý quyền truy cập dịch vụ (Access Control)

Service Provider tự quản lý danh sách tổ chức được phép truy cập từng dịch vụ:

```
Service: EE/GOV/12345678/population-register/getPerson/v1
Access Control List (ACL):
  ✓ EE/GOV/70000310/e-tax          (Tax Board được phép)
  ✓ EE/GOV/70001234/health-system  (Health System được phép)
  ✗ EE/COM/99999999/some-company   (Công ty tư nhân bị từ chối)
```

### Ví dụ thực tế các Information System tại Estonia

| Hệ thống                  | Vai trò             | Loại dịch vụ                 | Số lượng dịch vụ (ước tính) |
| ------------------------- | ------------------- | ---------------------------- | --------------------------- |
| Population Register (RR)  | Provider            | Dữ liệu dân cư, địa chỉ      | 20+                         |
| Tax Board (e-Tax/MTA)     | Consumer + Provider | Thu nhập, thuế, doanh nghiệp | 30+                         |
| Health Information System | Provider            | Hồ sơ y tế, đơn thuốc        | 15+                         |
| Police Information System | Consumer + Provider | Hồ sơ tội phạm, phương tiện  | 10+                         |
| Business Register (ÄR)    | Provider            | Thông tin doanh nghiệp       | 10+                         |
| Land Register (KR)        | Provider            | Thông tin bất động sản       | 8+                          |
| Banking Systems           | Consumer            | Xác thực, truy vấn dữ liệu   | -                           |
| Social Insurance Board    | Consumer + Provider | Bảo hiểm, trợ cấp            | 12+                         |

## 4.5. Certification Authority - CA (Cơ quan Chứng thực)

### Vai trò
Cấp phát và quản lý chứng chỉ số cho các thành phần trong hệ sinh thái X-Road. CA là bên thứ ba tin cậy, hoạt động độc lập với X-Road Operator.

### Chức năng chi tiết

| Loại chứng chỉ             | Cấp cho            | Mục đích                              | Thuật toán        |
| -------------------------- | ------------------ | ------------------------------------- | ----------------- |
| Authentication Certificate | Security Server    | Thiết lập TLS mutual auth giữa các SS | RSA 2048+ / ECDSA |
| Signing Certificate        | Tổ chức thành viên | Ký số thông điệp trao đổi             | RSA 2048+ / ECDSA |

### Vòng đời chứng chỉ trong X-Road

```
Tổ chức                    CA                    Security Server
    │                       │                           │
    │  1. Tạo key pair      │                           │
    │  2. Tạo CSR           │                           │
    │──────────────────────►│                           │
    │                       │  3. Xác minh danh tính    │
    │                       │  4. Cấp chứng chỉ         │
    │◄──────────────────────│                           │
    │  5. Import cert vào SS│                           │
    │──────────────────────────────────────────────────►│
    │                       │                           │ 6. Đăng ký cert
    │                       │                           │    với Central Server
    │                       │                           │
    │  [Trong quá trình sử dụng]                        │
    │                       │◄── OCSP Query ────────────│
    │                       │─── OCSP Response ────────►│
    │                       │    (GOOD / REVOKED)       │
    │                       │                           │
    │  [Khi hết hạn/thu hồi]│                           │
    │  7. Gia hạn hoặc      │                           │
    │     thu hồi cert      │                           │
    │──────────────────────►│                           │
    │                       │  8. Cập nhật CRL/OCSP     │
```

### Dịch vụ OCSP (Online Certificate Status Protocol)

OCSP cho phép kiểm tra trạng thái chứng chỉ theo thời gian thực, thay thế cho CRL (Certificate Revocation List) truyền thống:

| Tiêu chí        | CRL (truyền thống)            | OCSP (X-Road dùng)            |
| --------------- | ----------------------------- | ----------------------------- |
| Cơ chế          | Tải danh sách thu hồi định kỳ | Truy vấn trạng thái từng cert |
| Độ trễ cập nhật | Hàng giờ đến hàng ngày        | Gần thời gian thực            |
| Băng thông      | Cao (tải cả danh sách)        | Thấp (chỉ 1 cert)             |
| Caching         | Không hiệu quả                | Hiệu quả cao                  |
| X-Road sử dụng  | Không                         | Có (với caching)              |

### Quy tắc tin cậy
- Chỉ chứng chỉ do CA tin cậy (đăng ký trong Central Server) cấp mới được chấp nhận.
- Chứng chỉ từ CA không tin cậy bị coi là không hợp lệ, kết nối bị từ chối.
- Security Server kiểm tra theo thứ tự: CA có tin cậy không → chứng chỉ còn hiệu lực không → OCSP status = GOOD không.
- Một hệ sinh thái X-Road có thể có nhiều CA tin cậy đồng thời.

### CA tại Estonia

| CA                       | Loại chứng chỉ cấp       | Ghi chú                   |
| ------------------------ | ------------------------ | ------------------------- |
| SK ID Solutions (ESTEID) | Authentication + Signing | CA chính thức của Estonia |
| Telia                    | Authentication + Signing | CA thương mại             |
| DigiSign                 | Authentication           | CA cho doanh nghiệp       |

## 4.6. Time-Stamping Authority - TSA (Cơ quan Đóng dấu Thời gian)

### Vai trò
Cung cấp dịch vụ đóng dấu thời gian để chứng nhận sự tồn tại của dữ liệu tại một thời điểm cụ thể, theo chuẩn RFC 3161 (Internet X.509 PKI Time-Stamp Protocol).

### Cơ chế Batch Time-Stamping

```
Thông điệp 1 ─┐
Thông điệp 2 ─┤
Thông điệp 3 ─┼── Gom lại thành 1 batch ──► TSA ──► 1 Timestamp
Thông điệp 4 ─┤                                      cho cả batch
Thông điệp N ─┘
```

**Ưu điểm của batch time-stamping:**
- Giảm tải cho TSA: thay vì N request (mỗi thông điệp), chỉ cần 1 request cho cả batch.
- Tải TSA phụ thuộc vào số Security Server, KHÔNG phụ thuộc số thông điệp.
- Tiết kiệm chi phí vận hành TSA.

### Quy trình kỹ thuật (RFC 3161)

```
Security Server                              TSA
     │                                        │
     │  1. Tính hash của batch thông điệp     │
     │  2. Tạo TimeStampRequest               │
     │     (hash + policy OID + nonce)        │
     │───────────────────────────────────────►│
     │                                        │  3. Xác minh request
     │                                        │  4. Tạo TSTInfo:
     │                                        │     - version, policy
     │                                        │     - messageImprint (hash)
     │                                        │     - serialNumber
     │                                        │     - genTime (thời gian chính xác)
     │                                        │  5. Ký TSTInfo bằng TSA key
     │◄───────────────────────────────────────│
     │  6. Nhận TimeStampToken (TST)          │
     │  7. Lưu TST cùng với message log       │
```

### So sánh TSA với các cơ chế thời gian khác

| Tiêu chí           | Đồng hồ hệ thống | NTP      | TSA (RFC 3161) |
| ------------------ | ---------------- | -------- | -------------- |
| Độ tin cậy pháp lý | Không            | Không    | Có             |
| Chống giả mạo      | Không            | Không    | Có (chữ ký số) |
| Bằng chứng tòa án  | Không            | Không    | Có             |
| Chi phí            | Miễn phí         | Miễn phí | Có phí         |
| X-Road sử dụng     | Không            | Không    | Có             |

### Ý nghĩa pháp lý
- Kết hợp chữ ký số + dấu thời gian = bằng chứng chống chối bỏ (non-repudiation) đầy đủ.
- Chứng minh dữ liệu tồn tại tại thời điểm cụ thể, không thể phủ nhận.
- Timestamp do TSA cấp có giá trị pháp lý theo eIDAS (EU) và Luật Giao dịch điện tử.
- Chỉ TSA tin cậy (đăng ký trong Central Server) mới được sử dụng.

## 4.7. Bảng tổng hợp các thành phần

| Thành phần          | Vai trò chính                                 | Quản lý bởi           | Bắt buộc?        |
| ------------------- | --------------------------------------------- | --------------------- | ---------------- |
| Central Server      | Cấu hình toàn cục, danh sách thành viên       | X-Road Operator (RIA) | Có               |
| Configuration Proxy | Phân phối cấu hình, tăng HA                   | X-Road Operator       | Không (tùy chọn) |
| Security Server     | Điểm truy cập X-Road, bảo mật, logging        | Tổ chức thành viên    | Có               |
| Information System  | Hệ thống nghiệp vụ, sản xuất/tiêu thụ dịch vụ | Tổ chức thành viên    | Có               |
| CA                  | Cấp chứng chỉ xác thực và ký số               | Bên thứ ba tin cậy    | Có               |
| TSA                 | Đóng dấu thời gian cho giao dịch              | Bên thứ ba tin cậy    | Có               |

## 4.8. Mối quan hệ giữa các thành phần

```
                    ┌─────────────┐
                    │   Central   │
                    │   Server    │
                    └──────┬──────┘
                           │ Global Config (HTTP)
                    ┌──────▼──────┐
                    │   Config    │ (optional)
                    │   Proxy     │
                    └──────┬──────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
   │  Security   │  │  Security   │  │  Security   │
   │  Server A   │◄►│  Server B   │◄►│  Server C   │
   └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
          │                │                │
   ┌──────▼──────┐  ┌──────▼──────┐  ┌──────▼──────┐
   │    Info     │  │    Info     │  │    Info     │
   │  System A   │  │  System B   │  │  System C   │
   └─────────────┘  └─────────────┘  └─────────────┘

   ┌─────────────┐  ┌─────────────┐
   │     CA      │  │     TSA     │
   │ (Chứng chỉ) │  │ (Thời gian) │
   └─────────────┘  └─────────────┘
```