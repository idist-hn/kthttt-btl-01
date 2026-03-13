# PHẦN 3: MÔ HÌNH KIẾN TRÚC X-ROAD

## 3.1. Tổng quan kiến trúc

X-Road là một nền tảng trao đổi dữ liệu phân tán (distributed data exchange platform) hoạt động như một lớp trung gian (middleware layer) giữa các hệ thống thông tin. Kiến trúc tuân theo mô hình phi tập trung, trong đó dữ liệu được trao đổi trực tiếp giữa các bên thông qua Security Server, không qua bất kỳ điểm trung tâm nào.

### Đặc điểm kiến trúc cốt lõi

| Đặc điểm       | Mô tả                                                  |
| -------------- | ------------------------------------------------------ |
| Mô hình        | Phi tập trung (Decentralized)                          |
| Topology       | Peer-to-peer (qua Security Server)                     |
| Giao thức      | REST, SOAP                                             |
| Bảo mật        | TLS + Digital Signature + Time-stamping                |
| Quản trị       | Phối hợp trung tâm (Central Server)                    |
| Mã nguồn       | Open-source (MIT License)                              |
| Phát triển bởi | NIIS (Nordic Institute for Interoperability Solutions) |

### Các thành phần chính của hệ sinh thái

Một hệ sinh thái X-Road bao gồm:
- **Central Services:** Central Server + Configuration Proxy
- **Security Servers:** Điểm truy cập vào X-Road cho mỗi tổ chức
- **Information Systems:** Các hệ thống nghiệp vụ sản xuất/tiêu thụ dịch vụ
- **Trust Service Authorities:** TSA (đóng dấu thời gian) + CA (chứng thực)

## 3.2. Sơ đồ kiến trúc tổng thể

```
┌─────────────────────────────────────────────────────────────────────┐
│                        X-ROAD ECOSYSTEM                            │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    CENTRAL SERVICES                          │   │
│  │  ┌─────────────────┐    ┌──────────────────────┐            │   │
│  │  │  Central Server  │    │ Configuration Proxy  │            │   │
│  │  │  - Member Registry│   │ - Global Config      │            │   │
│  │  │  - Security Policy│   │   Distribution       │            │   │
│  │  │  - Trusted CAs    │   │                      │            │   │
│  │  │  - Trusted TSAs   │   │                      │            │   │
│  │  └─────────────────┘    └──────────────────────┘            │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                              │                                      │
│                    Global Configuration (HTTP)                      │
│                              │                                      │
│  ┌───────────────────────────┼──────────────────────────────────┐   │
│  │                           ▼                                  │   │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │   │
│  │  │  Security    │◄──►│  Security    │◄──►│  Security    │    │   │
│  │  │  Server A    │TLS │  Server B    │TLS │  Server C    │    │   │
│  │  │  (Consumer)  │    │  (Provider)  │    │  (Both)      │    │   │
│  │  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘   │   │
│  │         │                   │                    │           │   │
│  │    REST/SOAP           REST/SOAP            REST/SOAP       │   │
│  │         │                   │                    │           │   │
│  │  ┌──────▼───────┐    ┌──────▼───────┐    ┌──────▼───────┐  │   │
│  │  │ Information  │    │ Information  │    │ Information  │   │   │
│  │  │ System A     │    │ System B     │    │ System C     │   │   │
│  │  │ (e-Tax)      │    │ (e-Health)   │    │ (e-Police)   │   │   │
│  │  └──────────────┘    └──────────────┘    └──────────────┘   │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                   TRUST SERVICES                             │   │
│  │  ┌─────────────────────┐    ┌─────────────────────┐         │   │
│  │  │ Certification       │    │ Time-Stamping        │         │   │
│  │  │ Authority (CA)      │    │ Authority (TSA)      │         │   │
│  │  │ - Auth Certificates │    │ - Batch Timestamping │         │   │
│  │  │ - Sign Certificates │    │ - Proof of Existence │         │   │
│  │  └─────────────────────┘    └─────────────────────┘         │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```



## 3.3. Phân tích kiến trúc theo tầng (Layered Architecture)

X-Road có thể được phân tích theo 4 tầng kiến trúc:

### Tầng 1: Quản trị (Governance Layer)
- **Central Server:** Quản lý danh sách thành viên, chính sách bảo mật, cấu hình toàn cục.
- **Configuration Proxy:** Phân phối cấu hình, tăng tính sẵn sàng.
- Vai trò: Đảm bảo tính nhất quán và tin cậy của toàn bộ hệ sinh thái.

### Tầng 2: Bảo mật (Security Layer)
- **Security Server:** Mã hóa TLS, ký số, xác thực, logging.
- **CA:** Cấp chứng chỉ xác thực và ký số.
- **TSA:** Đóng dấu thời gian cho giao dịch.
- Vai trò: Đảm bảo tính bảo mật, toàn vẹn, chống chối bỏ.

### Tầng 3: Trao đổi dữ liệu (Data Exchange Layer)
- **X-Road Protocol:** Giao thức trao đổi thông điệp chuẩn hóa.
- Hỗ trợ REST và SOAP.
- Định tuyến dựa trên organization + service identifiers.
- Vai trò: Cung cấp kênh trao đổi dữ liệu chuẩn hóa, an toàn.

### Tầng 4: Ứng dụng (Application Layer)
- **Information Systems:** Các hệ thống nghiệp vụ (e-Tax, e-Health, e-Police...).
- Service Consumer và Service Provider.
- Vai trò: Cung cấp dịch vụ thực tế cho người dùng cuối.

```
┌─────────────────────────────────────────────┐
│  Tầng 4: ỨNG DỤNG (Application Layer)      │
│  e-Tax, e-Health, e-Police, e-Business...   │
│  Service Consumer ↔ Service Provider        │
├─────────────────────────────────────────────┤
│  Tầng 3: TRAO ĐỔI DỮ LIỆU (Data Exchange) │
│  X-Road Protocol (REST/SOAP)                │
│  Message routing, Service discovery         │
├─────────────────────────────────────────────┤
│  Tầng 2: BẢO MẬT (Security Layer)          │
│  Security Server: TLS, Digital Signature    │
│  CA: Certificates │ TSA: Time-stamping      │
├─────────────────────────────────────────────┤
│  Tầng 1: QUẢN TRỊ (Governance Layer)       │
│  Central Server: Member Registry, Policy    │
│  Configuration Proxy: Config Distribution   │
└─────────────────────────────────────────────┘
```

## 3.4. Mô hình luồng dữ liệu (Data Flow Model)

Khi Service Consumer muốn truy vấn dữ liệu từ Service Provider:

```
Service Consumer          Security Server A        Security Server B        Service Provider
     (Client)              (Consumer Side)          (Provider Side)           (Server)
        │                        │                        │                      │
        │  1. REST/SOAP Request  │                        │                      │
        │───────────────────────►│                        │                      │
        │                        │  2. Sign + Encrypt     │                      │
        │                        │     (TLS Channel)      │                      │
        │                        │───────────────────────►│                      │
        │                        │                        │  3. Verify + Decrypt │
        │                        │                        │  4. Forward Request  │
        │                        │                        │─────────────────────►│
        │                        │                        │                      │
        │                        │                        │  5. Response         │
        │                        │                        │◄─────────────────────│
        │                        │  6. Sign + Encrypt     │                      │
        │                        │◄───────────────────────│                      │
        │  7. Response           │                        │                      │
        │◄───────────────────────│                        │                      │
        │                        │                        │                      │
        │  [Cả hai SS đều log    │  [Time-stamp + Log]    │                      │
        │   và time-stamp]       │                        │                      │
```

### Chi tiết các bước

| Bước | Hành động                                                   | Thành phần thực hiện                  |
| ---- | ----------------------------------------------------------- | ------------------------------------- |
| 1    | Service Consumer gửi yêu cầu REST/SOAP                      | Client → Security Server A            |
| 2    | Ký số thông điệp, thiết lập kênh TLS, gửi thông điệp mã hóa | Security Server A                     |
| 3    | Xác minh chữ ký, giải mã, kiểm tra quyền truy cập           | Security Server B                     |
| 4    | Chuyển tiếp yêu cầu đến Service Provider                    | Security Server B → Server            |
| 5    | Xử lý yêu cầu và trả kết quả                                | Service Provider                      |
| 6    | Ký số phản hồi, gửi qua kênh TLS                            | Security Server B → Security Server A |
| 7    | Xác minh và chuyển phản hồi đến Consumer                    | Security Server A → Client            |
| Log  | Ghi nhật ký + đóng dấu thời gian                            | Cả hai Security Server                |

### Đặc điểm quan trọng của luồng dữ liệu

1. **Dữ liệu không đi qua Central Server:** Central Server chỉ cung cấp cấu hình, không tham gia vào luồng dữ liệu thực tế.
2. **Bảo mật hai lớp:** TLS bảo vệ kênh truyền + Chữ ký số bảo vệ nội dung thông điệp.
3. **Logging đối xứng:** Cả hai bên đều lưu nhật ký, đảm bảo bằng chứng giao dịch.
4. **Transparent cho ứng dụng:** Giao thức giống nhau cho cả consumer và provider, Security Server "trong suốt" với ứng dụng.

## 3.5. Mô hình Federation (Liên kết xuyên biên giới)

X-Road hỗ trợ federation - liên kết hai hệ sinh thái X-Road khác nhau để trao đổi dữ liệu xuyên biên giới.

```
┌──────────────────────┐         ┌──────────────────────┐
│   X-Road Estonia     │         │   X-Road Finland     │
│                      │         │                      │
│  ┌────────────────┐  │         │  ┌────────────────┐  │
│  │ Central Server │  │◄───────►│  │ Central Server │  │
│  │   (Estonia)    │  │ Config  │  │   (Finland)    │  │
│  └────────────────┘  │ Exchange│  └────────────────┘  │
│                      │         │                      │
│  ┌────────────────┐  │         │  ┌────────────────┐  │
│  │ Security Server│  │◄──TLS──►│  │ Security Server│  │
│  │   (EE member)  │  │  Data   │  │   (FI member)  │  │
│  └────────────────┘  │ Exchange│  └────────────────┘  │
│                      │         │                      │
└──────────────────────┘         └──────────────────────┘
```

**Cơ chế Federation:**
- Hai Central Server trao đổi cấu hình toàn cục với nhau.
- Thành viên của hệ sinh thái A có thể truy cập dịch vụ của hệ sinh thái B và ngược lại.
- Bảo mật và logging vẫn được đảm bảo đầy đủ.
- Federation Estonia-Finland được thiết lập từ tháng 2/2018.

## 3.6. So sánh X-Road với các mô hình kiến trúc khác

| Tiêu chí                   | X-Road (Estonia)           | ESB (Enterprise Service Bus) | API Gateway (tập trung) |
| -------------------------- | -------------------------- | ---------------------------- | ----------------------- |
| Topology                   | Phi tập trung (P2P)        | Tập trung (Hub)              | Tập trung (Gateway)     |
| Điểm lỗi đơn               | Không                      | Có (ESB là SPOF)             | Có (Gateway là SPOF)    |
| Dữ liệu đi qua trung tâm   | Không                      | Có                           | Có                      |
| Scalability                | Cao (tự nhiên)             | Hạn chế (bottleneck)         | Trung bình              |
| Bảo mật tích hợp           | Có (TLS + Signature + TSA) | Tùy cấu hình                 | Tùy cấu hình            |
| Non-repudiation            | Có (built-in)              | Không                        | Không                   |
| Multi-tenancy              | Có                         | Không                        | Có                      |
| Open-source                | Có                         | Tùy sản phẩm                 | Tùy sản phẩm            |
| Cross-border federation    | Có                         | Không                        | Không                   |
| Chi phí vận hành trung tâm | Thấp                       | Cao                          | Trung bình              |

## 3.7. Kiến trúc nội bộ Security Server

Security Server không phải là một ứng dụng đơn lẻ mà là một hệ thống gồm nhiều process phối hợp với nhau.

### 3.7.1. Các process chính

```
┌─────────────────────────────────────────────────────────────────┐
│                      SECURITY SERVER                            │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    xroad-proxy                           │   │
│  │                                                          │   │
│  │  Port C (Internal) ◄── REST/SOAP từ Information System  │   │
│  │  Port S (External) ◄── TLS từ Security Server khác      │   │
│  │  Port O (OCSP)     ◄── Upload OCSP responses            │   │
│  │                                                          │   │
│  │  Xử lý: routing, signing, verification, logging         │   │
│  └──────────────────┬───────────────────────────────────────┘   │
│                     │                                           │
│         ┌───────────┼───────────┐                               │
│         ▼           ▼           ▼                               │
│  ┌────────────┐ ┌──────────┐ ┌──────────────────────────────┐  │
│  │xroad-signer│ │xroad-    │ │    xroad-messagelog          │  │
│  │            │ │confclient│ │                              │  │
│  │ Lưu trữ   │ │          │ │ Ghi log request + response   │  │
│  │ private   │ │ Tải và   │ │ Đóng dấu thời gian (TSA)     │  │
│  │ keys      │ │ cache    │ │ Lưu trữ bằng chứng giao dịch │  │
│  │ Thực hiện │ │ Global   │ │                              │  │
│  │ ký số     │ │ Config   │ │                              │  │
│  └────────────┘ └──────────┘ └──────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              xroad-proxy-ui-api                          │   │
│  │  Web UI + Management REST API cho quản trị viên          │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 3.7.2. Chức năng từng process

| Process            | Vai trò                                             | Giao tiếp                   |
| ------------------ | --------------------------------------------------- | --------------------------- |
| xroad-proxy        | Xử lý toàn bộ luồng thông điệp (C/S/O ports)        | Nhận từ IS, gửi đến SS khác |
| xroad-signer       | Quản lý private keys, thực hiện ký số và xác minh   | Được gọi bởi xroad-proxy    |
| xroad-confclient   | Tải và cache Global Configuration từ Central Server | HTTP đến Central Server     |
| xroad-messagelog   | Ghi nhật ký giao dịch, gửi batch timestamp đến TSA  | Được gọi bởi xroad-proxy    |
| xroad-proxy-ui-api | Cung cấp Web UI và Management API                   | HTTPS cho admin             |

### 3.7.3. Luồng xử lý thông điệp bên trong Security Server

**Phía Consumer (gửi request):**
```
IS gửi request
    │
    ▼
xroad-proxy (Port C)
    │
    ├─► xroad-signer: ký số thông điệp bằng Signing Key của tổ chức
    │
    ├─► xroad-confclient: tra cứu địa chỉ Security Server đích
    │
    ├─► xroad-signer: lấy Authentication Certificate để thiết lập TLS
    │
    ├─► Gửi thông điệp đã ký qua TLS đến Security Server Provider
    │
    └─► xroad-messagelog: ghi log request + gửi batch timestamp
```

**Phía Provider (nhận request):**
```
Nhận thông điệp qua TLS (Port S)
    │
    ▼
xroad-proxy
    │
    ├─► Xác minh TLS certificate của Security Server gửi
    │
    ├─► xroad-signer: xác minh chữ ký số của thông điệp
    │
    ├─► Kiểm tra OCSP status của chứng chỉ
    │
    ├─► Kiểm tra quyền truy cập (ACL)
    │
    ├─► Chuyển tiếp request đến Information System (Port nội bộ)
    │
    └─► xroad-messagelog: ghi log request nhận được
```

### 3.7.4. Quản lý khóa trong xroad-signer

xroad-signer là thành phần bảo mật nhất trong Security Server:
- Lưu trữ private keys trong hardware security module (HSM) hoặc software keystore.
- Không bao giờ để private key ra ngoài process.
- Mỗi tổ chức (client) có Signing Key riêng.
- Security Server có Authentication Key riêng (dùng cho TLS).
- Hỗ trợ nhiều token (hardware/software) đồng thời.


## 3.8. Hệ thống định danh và giao thức

### 3.8.1. X-Road Identifier Scheme

X-Road sử dụng hệ thống định danh phân cấp để xác định duy nhất mọi thành phần trong hệ sinh thái:

```
INSTANCE / CLASS / MEMBER / SUBSYSTEM / SERVICE / VERSION
   (1)      (2)     (3)       (4)         (5)       (6)

(1) INSTANCE   : Định danh hệ sinh thái X-Road (ví dụ: EE, FI, ee-dev)
(2) CLASS      : Phân loại tổ chức (GOV, COM, NGO, NEE...)
(3) MEMBER     : Mã định danh tổ chức (business registry code)
(4) SUBSYSTEM  : Mã hệ thống thông tin cụ thể (tùy chọn)
(5) SERVICE    : Tên dịch vụ (tùy chọn)
(6) VERSION    : Phiên bản dịch vụ (tùy chọn)
```

**Ví dụ thực tế:**
```
EE/GOV/70000310/DHX          ← Subsystem DHX của Bộ Nội vụ Estonia
EE/COM/12345678/billing      ← Subsystem billing của công ty tư nhân
EE/GOV/70000310/DHX/sendDocument/v1  ← Service cụ thể với version
```

**Phân loại Member Class tại Estonia:**
| Class | Ý nghĩa                           |
| ----- | --------------------------------- |
| GOV   | Cơ quan nhà nước (Government)     |
| COM   | Doanh nghiệp tư nhân (Commercial) |
| NGO   | Tổ chức phi lợi nhuận             |
| NEE   | Tổ chức không đăng ký tại Estonia |

### 3.8.2. Giao thức REST (X-Road Message Protocol for REST)

Khi Information System gửi REST request qua Security Server, các HTTP header bắt buộc:

```http
GET /api/person/12345678 HTTP/1.1
Host: security-server.example.com:8080

X-Road-Client: EE/GOV/70000310/e-tax
X-Road-Service: EE/GOV/12345678/population-register/getPerson/v1
X-Road-Id: 4894e35d-bf0f-44a6-867a-8e51f1daa7f0
X-Road-UserId: EE38001085718
X-Road-Issue: REF-12345
```

**Giải thích các header:**
| Header         | Bắt buộc | Mô tả                                |
| -------------- | -------- | ------------------------------------ |
| X-Road-Client  | Có       | Identifier của tổ chức gửi request   |
| X-Road-Service | Có       | Identifier của dịch vụ cần gọi       |
| X-Road-Id      | Có       | UUID duy nhất cho mỗi transaction    |
| X-Road-UserId  | Không    | ID người dùng cuối thực hiện request |
| X-Road-Issue   | Không    | Mã tham chiếu nghiệp vụ              |

Security Server tự động thêm các header bảo mật khi chuyển tiếp:
```http
X-Road-Request-Hash: sha512:abc123...
X-Road-Version: 7.x.x
```

### 3.8.3. Giao thức SOAP (X-Road Message Protocol for SOAP)

Với SOAP, thông tin định danh được nhúng vào SOAP Header:

```xml
<SOAP-ENV:Envelope>
  <SOAP-ENV:Header>
    <xroad:client id:objectType="SUBSYSTEM">
      <id:xRoadInstance>EE</id:xRoadInstance>
      <id:memberClass>GOV</id:memberClass>
      <id:memberCode>70000310</id:memberCode>
      <id:subsystemCode>e-tax</id:subsystemCode>
    </xroad:client>
    <xroad:service id:objectType="SERVICE">
      <id:xRoadInstance>EE</id:xRoadInstance>
      <id:memberClass>GOV</id:memberClass>
      <id:memberCode>12345678</id:memberCode>
      <id:subsystemCode>population-register</id:subsystemCode>
      <id:serviceCode>getPerson</id:serviceCode>
      <id:serviceVersion>v1</id:serviceVersion>
    </xroad:service>
    <xroad:id>4894e35d-bf0f-44a6-867a-8e51f1daa7f0</xroad:id>
    <xroad:userId>EE38001085718</xroad:userId>
  </SOAP-ENV:Header>
  <SOAP-ENV:Body>
    <!-- Nội dung request -->
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

### 3.8.4. Service Discovery qua Metadata Protocol

Information System có thể khám phá dịch vụ khả dụng qua X-Road Metadata Protocol:

```
GET /r1/{instance}/{class}/{member}/{subsystem}/listMethods
→ Trả về danh sách tất cả dịch vụ của subsystem đó

GET /r1/{instance}/{class}/{member}/{subsystem}/getOpenAPI?serviceCode=xxx
→ Trả về OpenAPI3 spec của dịch vụ REST

GET /r1/{instance}/{class}/{member}/{subsystem}/getWsdl?serviceCode=xxx
→ Trả về WSDL của dịch vụ SOAP
```


## 3.9. Cơ chế phân phối cấu hình toàn cục (Global Configuration)

### 3.9.1. Tổng quan cơ chế

Global Configuration là cơ chế đảm bảo mọi Security Server trong hệ sinh thái đều có thông tin nhất quán về thành viên, chứng chỉ tin cậy, và các tham số hệ thống.

```
┌─────────────────────────────────────────────────────────────────┐
│                      CENTRAL SERVER                             │
│                                                                 │
│  1. Tổng hợp thông tin:                                         │
│     - Danh sách thành viên + Security Server                    │
│     - Danh sách CA tin cậy + OCSP URLs                          │
│     - Danh sách TSA tin cậy                                     │
│     - Tham số kỹ thuật                                          │
│                                                                 │
│  2. Ký số toàn bộ gói cấu hình bằng Configuration Signing Key   │
│                                                                 │
│  3. Publish lên HTTP endpoint (Configuration Source)            │
└──────────────────────────────┬──────────────────────────────────┘
                               │ HTTP (mỗi 60 giây)
                               ▼
              ┌────────────────────────────────┐
              │      CONFIGURATION PROXY       │ (tùy chọn)
              │  Cache + phân phối lại         │
              └────────────────┬───────────────┘
                               │ HTTP
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
       ┌────────────┐  ┌────────────┐  ┌────────────┐
       │ Security   │  │ Security   │  │ Security   │
       │ Server A   │  │ Server B   │  │ Server C   │
       │            │  │            │  │            │
       │ 4. Tải về  │  │ 4. Tải về  │  │ 4. Tải về  │
       │ 5. Xác minh│  │ 5. Xác minh│  │ 5. Xác minh│
       │    chữ ký  │  │    chữ ký  │  │    chữ ký  │
       │ 6. Áp dụng │  │ 6. Áp dụng │  │ 6. Áp dụng │
       └────────────┘  └────────────┘  └────────────┘
```

### 3.9.2. Configuration Anchor và Trust Anchor

**Configuration Anchor** là file XML chứa:
- URL của Configuration Source (Central Server hoặc Configuration Proxy).
- Hash của Configuration Signing Certificate (dùng để xác minh chữ ký).
- Instance identifier của hệ sinh thái.

```xml
<configurationAnchor>
  <instanceIdentifier>EE</instanceIdentifier>
  <source>
    <downloadURL>http://central-server.example.ee/internalconf</downloadURL>
    <verificationCert>MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A...</verificationCert>
  </source>
  <generatedAt>2024-01-15T10:30:00Z</generatedAt>
</configurationAnchor>
```

**Quy trình phân phối Configuration Anchor:**
1. X-Road Operator tạo Configuration Anchor từ Central Server.
2. Phân phối file anchor đến tất cả Security Server (out-of-band, ví dụ: email, portal).
3. Security Server admin upload anchor vào Security Server.
4. Từ đó, Security Server tự động tải và xác minh Global Configuration.

**Ý nghĩa bảo mật:** Ngay cả khi kẻ tấn công giả mạo Central Server, Security Server vẫn từ chối cấu hình giả vì không khớp với hash trong anchor.

### 3.9.3. Cấu trúc gói Global Configuration

```
Global Configuration Package (đã ký số)
├── Shared Parameters (public)
│   ├── X-Road instance identifier
│   ├── List of Members + Security Servers
│   │   ├── Member: EE/GOV/70000310 (Bộ Nội vụ)
│   │   │   └── Security Server: EE/GOV/70000310/ss1
│   │   ├── Member: EE/GOV/70001234 (Bộ Tài chính)
│   │   │   └── Security Server: EE/GOV/70001234/ss1
│   │   └── ...
│   ├── List of Trusted CAs
│   │   ├── CA Certificate (PEM)
│   │   ├── OCSP Responder URL
│   │   └── Authentication/Signing cert profiles
│   ├── List of Trusted TSAs
│   │   ├── TSA Certificate (PEM)
│   │   └── TSA URL
│   └── Configuration Expiry Time (mặc định: 24 giờ)
│
└── Private Parameters (chỉ cho nội bộ)
    ├── Management Service Provider
    ├── Configuration Anchor (cho federation)
    └── Authentication Certificate Registration Service URL
```

### 3.9.4. Vòng đời cấu hình

| Sự kiện                            | Hành động                                                          |
| ---------------------------------- | ------------------------------------------------------------------ |
| Thêm thành viên mới                | Central Server cập nhật → Security Server tải trong 60 giây        |
| Thu hồi chứng chỉ CA               | Central Server cập nhật OCSP URL → Security Server cập nhật        |
| Central Server ngừng hoạt động     | Security Server tiếp tục dùng bản cache (tối đa 24 giờ)            |
| Cấu hình hết hạn                   | Security Server từ chối kết nối mới cho đến khi có cấu hình mới    |
| Thay đổi Configuration Signing Key | Phải phân phối lại Configuration Anchor đến tất cả Security Server |


## 3.10. Cơ chế bảo mật chi tiết

### 3.10.1. Hạ tầng khóa công khai (PKI) trong X-Road

X-Road xây dựng PKI hai tầng riêng biệt cho hai mục đích khác nhau:

```
┌─────────────────────────────────────────────────────────────────┐
│                    PKI TRONG X-ROAD                             │
│                                                                 │
│  Tầng 1: Authentication PKI                                     │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  CA (Trusted)                                           │    │
│  │    └── Authentication Certificate (cấp cho SS)         │    │
│  │         └── Dùng để: Thiết lập TLS giữa Security Server │    │
│  │              Xác thực danh tính Security Server         │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│  Tầng 2: Signing PKI                                            │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  CA (Trusted)                                           │    │
│  │    └── Signing Certificate (cấp cho từng tổ chức)      │    │
│  │         └── Dùng để: Ký số thông điệp trao đổi         │    │
│  │              Xác thực danh tính tổ chức gửi             │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

**Tại sao cần hai loại chứng chỉ riêng biệt?**
- Authentication cert xác thực Security Server (hạ tầng kỹ thuật).
- Signing cert xác thực tổ chức thành viên (trách nhiệm pháp lý).
- Tách biệt giúp: một Security Server có thể phục vụ nhiều tổ chức (multi-tenancy), mỗi tổ chức có Signing cert riêng.

### 3.10.2. Cơ chế OCSP Caching

OCSP (Online Certificate Status Protocol) kiểm tra chứng chỉ có bị thu hồi không. X-Road tối ưu hóa bằng caching:

```
Lần đầu (Cold start):
Security Server ──► OCSP Responder (CA)
                 ◄── OCSP Response (có chữ ký, có thời hạn)
                 └── Cache OCSP Response cục bộ

Các lần sau (Cache hit):
Security Server ──► Dùng OCSP Response từ cache
                    (không cần gọi OCSP Responder)

Chia sẻ OCSP trong message exchange:
Security Server A ──► Gửi kèm OCSP Response của mình
Security Server B ──► Nhận + cache OCSP Response của A
                      (không cần gọi OCSP Responder riêng)
```

**Lợi ích của OCSP caching:**
- Giảm tải cho OCSP Responder (CA).
- Giảm độ trễ khi xử lý thông điệp.
- Hoạt động được khi OCSP Responder tạm thời không khả dụng.
- OCSP Response được chia sẻ giữa các Security Server → tiết kiệm tài nguyên.

### 3.10.3. Quy trình ký số và xác minh thông điệp

**Ký số (tại Security Server Consumer):**
```
1. Tạo thông điệp X-Road (header + body)
2. Tính hash của thông điệp (SHA-256/SHA-512)
3. Gửi hash đến xroad-signer
4. xroad-signer ký hash bằng Signing Private Key của tổ chức
5. Đính kèm chữ ký + Signing Certificate vào thông điệp
6. Đính kèm OCSP Response của Signing Certificate
7. Gửi thông điệp đã ký qua kênh TLS
```

**Xác minh (tại Security Server Provider):**
```
1. Nhận thông điệp qua TLS
2. Trích xuất Signing Certificate từ thông điệp
3. Kiểm tra: Certificate có do CA tin cậy cấp không?
   (tra cứu trong Global Configuration)
4. Kiểm tra: OCSP Response có hợp lệ không?
   (status = GOOD, chưa hết hạn)
5. Xác minh chữ ký số bằng Signing Public Key
6. Kiểm tra: Tổ chức có quyền truy cập dịch vụ không?
   (ACL của Service Provider)
7. Nếu tất cả OK → chuyển tiếp request đến Information System
```

### 3.10.4. TLS Mutual Authentication giữa Security Server

Khác với TLS thông thường (chỉ server xác thực), X-Road dùng TLS mutual authentication (mTLS):

```
Security Server A                    Security Server B
(Consumer)                           (Provider)
     │                                     │
     │──── ClientHello ───────────────────►│
     │◄─── ServerHello + Server Cert ──────│
     │     (Authentication Cert của SS B)  │
     │                                     │
     │──── Client Cert ───────────────────►│
     │     (Authentication Cert của SS A)  │
     │                                     │
     │  Cả hai xác minh cert của nhau:     │
     │  - Do CA tin cậy cấp?               │
     │  - Còn hiệu lực (OCSP)?             │
     │  - Có trong Global Config không?    │
     │                                     │
     │◄══════ Kênh TLS đã thiết lập ══════►│
     │        (Mã hóa hai chiều)           │
```

**Ý nghĩa:** Cả hai Security Server đều xác thực lẫn nhau trước khi trao đổi dữ liệu. Không thể có Security Server giả mạo tham gia vào hệ sinh thái.

### 3.10.5. Tổng hợp các lớp bảo mật

| Lớp                 | Cơ chế                     | Bảo vệ chống lại            |
| ------------------- | -------------------------- | --------------------------- |
| Kênh truyền         | TLS 1.2/1.3                | Nghe lén, Man-in-the-middle |
| Xác thực server     | mTLS (Authentication Cert) | Security Server giả mạo     |
| Xác thực tổ chức    | Signing Certificate        | Tổ chức giả mạo             |
| Toàn vẹn thông điệp | Chữ ký số (RSA/ECDSA)      | Thay đổi nội dung           |
| Chống chối bỏ       | Chữ ký số + TSA timestamp  | Phủ nhận giao dịch          |
| Kiểm soát truy cập  | ACL tại Service Provider   | Truy cập trái phép          |
| Kiểm tra thu hồi    | OCSP (cached)              | Chứng chỉ bị thu hồi        |
| Audit trail         | Message log (cả hai phía)  | Xóa bằng chứng giao dịch    |
