# PHẦN 6: CÁC HỆ THỐNG TÍCH HỢP VÀ LUỒNG TRAO ĐỔI DỮ LIỆU

## 6.1. Bản đồ hệ sinh thái X-Road Estonia

### 6.1.1. Tổng quan quy mô

Tính đến năm 2024, hệ sinh thái X-Road tại Estonia bao gồm:
- **Hơn 3.000 dịch vụ** được công bố trên X-Road
- **Hơn 900 tổ chức** tham gia (cơ quan nhà nước + doanh nghiệp tư nhân)
- **Hơn 2 tỷ lượt truy vấn/năm** qua X-Road
- **99% dịch vụ công** có thể thực hiện trực tuyến

### 6.1.2. Phân loại các hệ thống theo nhóm nghiệp vụ

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    HỆ SINH THÁI X-ROAD ESTONIA                          │
│                                                                         │
│  ┌─────────────────────┐    ┌─────────────────────┐                     │
│  │   NHÓM DÂN CƯ       │    │   NHÓM TÀI CHÍNH    │                     │
│  │                     │    │                     │                     │
│  │ • Population Reg.   │    │ • Tax Board (MTA)   │                     │
│  │ • Social Insurance  │    │ • Customs Board     │                     │
│  │ • Health Info Sys.  │    │ • Business Register │                     │
│  │ • Family Register   │    │ • Banking Systems   │                     │
│  └──────────┬──────────┘    └──────────┬──────────┘                     │
│             │                          │                                │
│             └──────────┬───────────────┘                                │
│                        │                                                │
│                   X-ROAD LAYER                                          │
│                        │                                                │
│             ┌──────────┴───────────────┐                                │
│             │                          │                                │
│  ┌──────────▼──────────┐    ┌──────────▼──────────┐                     │
│  │   NHÓM TƯ PHÁP      │    │   NHÓM HẠ TẦNG      │                     │
│  │                     │    │                     │                     │
│  │ • Police Info Sys.  │    │ • Land Register     │                     │
│  │ • Court System      │    │ • Address Register  │                     │
│  │ • Prison Register   │    │ • Road Register     │                     │
│  │ • Notary System     │    │ • Building Register │                     │
│  └─────────────────────┘    └─────────────────────┘                     │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.1.3. Danh sách các hệ thống chính và vai trò

| Hệ thống                  | Tên tiếng Estonia                 | Nhóm      | Vai trò X-Road      | Dữ liệu cung cấp                             |
| ------------------------- | --------------------------------- | --------- | ------------------- | -------------------------------------------- |
| Population Register       | Rahvastikuregister (RR)           | Dân cư    | Provider            | Thông tin cá nhân, địa chỉ, quan hệ gia đình |
| Social Insurance Board    | Sotsiaalkindlustusamet (SKA)      | Dân cư    | Consumer + Provider | Trợ cấp, bảo hiểm, lương hưu                 |
| Health Information System | Tervise Infosüsteem (TIS)         | Y tế      | Provider            | Hồ sơ y tế, đơn thuốc, kết quả xét nghiệm    |
| Tax & Customs Board       | Maksu- ja Tolliamet (MTA)         | Tài chính | Consumer + Provider | Thu nhập, thuế, khai báo hải quan            |
| Business Register         | Äriregister (ÄR)                  | Tài chính | Provider            | Thông tin doanh nghiệp, người đại diện       |
| Land Register             | Kinnistusraamat (KR)              | Hạ tầng   | Provider            | Quyền sở hữu bất động sản                    |
| Address Register          | Aadressiandmete süsteem (ADS)     | Hạ tầng   | Provider            | Địa chỉ chuẩn hóa toàn quốc                  |
| Police & Border Guard     | Politsei- ja Piirivalveamet (PPA) | Tư pháp   | Consumer + Provider | Hồ sơ tội phạm, giấy tờ tùy thân             |
| Road Administration       | Maanteeamet                       | Hạ tầng   | Provider            | Đăng ký phương tiện, bằng lái xe             |
| Court System              | Kohtute infosüsteem               | Tư pháp   | Consumer + Provider | Hồ sơ tòa án, phán quyết                     |
| Banking Systems           | Pangad (SEB, Swedbank...)         | Tài chính | Consumer            | Xác thực khách hàng, truy vấn dữ liệu        |
| e-Prescription            | Digilugu                          | Y tế      | Consumer + Provider | Đơn thuốc điện tử, lịch sử dùng thuốc        |



## 6.2. Luồng trao đổi dữ liệu theo use case thực tế

### 6.2.1. Use Case: Khai thuế thu nhập cá nhân (e-Tax)

Đây là use case phổ biến nhất tại Estonia — 98% người dân khai thuế online, trung bình mất 3–5 phút.

**Các hệ thống tham gia:**
- **MTA (Tax Board)** — Consumer: truy vấn dữ liệu từ nhiều nguồn
- **Population Register (RR)** — Provider: cung cấp thông tin cá nhân
- **Social Insurance Board (SKA)** — Provider: cung cấp dữ liệu lương, đóng góp bảo hiểm
- **Business Register (ÄR)** — Provider: cung cấp thông tin doanh nghiệp của người nộp thuế

**Luồng dữ liệu:**
```
Công dân truy cập e-Tax Portal
         │
         ▼
    MTA (Tax Board)
    [Consumer SS: EE/GOV/MTA/e-tax]
         │
         ├──X-Road──► Population Register (RR)
         │            Truy vấn: GET /person/{id-code}
         │            Nhận: họ tên, địa chỉ, tình trạng hôn nhân
         │
         ├──X-Road──► Social Insurance Board (SKA)
         │            Truy vấn: GET /income/{id-code}/{year}
         │            Nhận: tổng thu nhập, đóng góp bảo hiểm xã hội
         │
         ├──X-Road──► Business Register (ÄR)
         │            Truy vấn: GET /company-roles/{id-code}
         │            Nhận: vai trò trong doanh nghiệp, cổ phần
         │
         ▼
    MTA tổng hợp → Tự động điền tờ khai thuế
         │
         ▼
    Công dân xem xét → Xác nhận bằng e-ID/Mobile-ID
         │
         ▼
    Hoàn tất khai thuế (3–5 phút)
```

**Đặc điểm kỹ thuật:**
- MTA gửi 3 request song song đến 3 hệ thống khác nhau qua X-Road.
- Mỗi request được ký số bằng Signing Key của MTA.
- Mỗi response được ký số bởi hệ thống cung cấp (RR, SKA, ÄR).
- Toàn bộ giao dịch được log và timestamp tại cả hai phía.

---

### 6.2.2. Use Case: Đăng ký doanh nghiệp mới (18 phút)

**Các hệ thống tham gia:**
- **Business Register (ÄR)** — Consumer + Provider: tiếp nhận đăng ký, cung cấp thông tin
- **Population Register (RR)** — Provider: xác minh danh tính người sáng lập
- **Tax Board (MTA)** — Consumer: tự động đăng ký mã số thuế
- **Social Insurance Board (SKA)** — Consumer: tự động đăng ký bảo hiểm xã hội

**Luồng dữ liệu:**
```
Người sáng lập điền form đăng ký doanh nghiệp online
         │
         ▼
    Business Register (ÄR)
    [EE/GOV/AR/business-register]
         │
         ├──X-Road──► Population Register (RR)
         │            Xác minh: danh tính người sáng lập hợp lệ?
         │            Nhận: thông tin cá nhân đã xác thực
         │
         │  [Sau khi ÄR phê duyệt đăng ký]
         │
         ├──X-Road──► Tax Board (MTA)
         │            Thông báo: doanh nghiệp mới EE/COM/{reg-code}
         │            MTA tự động cấp mã số thuế
         │
         ├──X-Road──► Social Insurance Board (SKA)
         │            Thông báo: doanh nghiệp mới có nhân viên
         │            SKA tự động thiết lập tài khoản bảo hiểm
         │
         ▼
    Doanh nghiệp được đăng ký đầy đủ (18 phút)
    Không cần đến bất kỳ cơ quan nào
```

---

### 6.2.3. Use Case: Bác sĩ truy vấn hồ sơ y tế bệnh nhân

**Các hệ thống tham gia:**
- **Hospital IS** — Consumer: bệnh viện truy vấn lịch sử y tế
- **Health Information System (TIS)** — Provider: cung cấp hồ sơ y tế tổng hợp
- **e-Prescription (Digilugu)** — Provider: cung cấp lịch sử đơn thuốc
- **Population Register (RR)** — Provider: xác minh danh tính bệnh nhân

**Luồng dữ liệu:**
```
Bệnh nhân đến khám tại bệnh viện
         │
         ▼
    Hospital Information System
    [EE/COM/{hospital-id}/his]
         │
         ├──X-Road──► Population Register (RR)
         │            Xác minh: ID code của bệnh nhân
         │            Nhận: họ tên, ngày sinh, địa chỉ
         │
         ├──X-Road──► Health Information System (TIS)
         │            Truy vấn: GET /patient/{id-code}/summary
         │            Nhận: chẩn đoán cũ, dị ứng, bệnh mãn tính
         │            Header: X-Road-UserId = {doctor-id-code}
         │
         ├──X-Road──► e-Prescription (Digilugu)
         │            Truy vấn: GET /prescriptions/{id-code}/active
         │            Nhận: đơn thuốc đang dùng, liều lượng
         │
         ▼
    Bác sĩ có đầy đủ thông tin → Khám và kê đơn
         │
         ▼
    Hospital IS ghi kết quả khám vào TIS qua X-Road
    (Hospital IS đóng vai trò Consumer VÀ Provider)
```

**Lưu ý bảo mật:** Header `X-Road-UserId` ghi lại ID của bác sĩ thực hiện truy vấn. Bệnh nhân có thể kiểm tra ai đã xem hồ sơ của mình qua Data Tracker.

---

### 6.2.4. Use Case: Ngân hàng xác thực khách hàng (KYC)

**Các hệ thống tham gia:**
- **Banking System** — Consumer: xác thực và tra cứu thông tin khách hàng
- **Population Register (RR)** — Provider: thông tin cá nhân
- **Business Register (ÄR)** — Provider: thông tin doanh nghiệp (cho khách hàng doanh nghiệp)
- **Police (PPA)** — Provider: kiểm tra tình trạng giấy tờ tùy thân

**Luồng dữ liệu:**
```
Khách hàng mở tài khoản ngân hàng
         │
         ▼
    Banking System
    [EE/COM/{bank-id}/kyc-service]
         │
         ├──X-Road──► Population Register (RR)
         │            Xác minh: ID code hợp lệ, thông tin khớp
         │            Nhận: họ tên, ngày sinh, địa chỉ hiện tại
         │
         ├──X-Road──► Police (PPA)
         │            Kiểm tra: giấy tờ tùy thân còn hiệu lực?
         │            Nhận: trạng thái CMND/hộ chiếu
         │
         ├──X-Road──► Business Register (ÄR) [nếu là doanh nghiệp]
         │            Truy vấn: thông tin pháp lý doanh nghiệp
         │            Nhận: người đại diện, cổ đông, trạng thái hoạt động
         │
         ▼
    Ngân hàng hoàn tất KYC tự động
    Không cần photocopy giấy tờ
```

---

### 6.2.5. Use Case: Cảnh sát kiểm tra phương tiện và lái xe

**Luồng dữ liệu:**
```
Cảnh sát dừng xe kiểm tra
         │
         ▼
    Police Mobile App / Police IS
    [EE/GOV/PPA/police-is]
         │
         ├──X-Road──► Road Administration (Maanteeamet)
         │            Truy vấn: GET /vehicle/{plate-number}
         │            Nhận: chủ xe, đăng kiểm, bảo hiểm
         │
         ├──X-Road──► Road Administration (Maanteeamet)
         │            Truy vấn: GET /driving-license/{id-code}
         │            Nhận: hạng bằng lái, hiệu lực, vi phạm
         │
         ├──X-Road──► Population Register (RR)
         │            Xác minh: danh tính lái xe
         │
         ▼
    Cảnh sát có đầy đủ thông tin trong vài giây
    Không cần kiểm tra giấy tờ vật lý
```


## 6.3. Mô hình tích hợp kỹ thuật

### 6.3.1. Cách thức Information System kết nối với Security Server

Security Server đóng vai trò reverse proxy — Information System chỉ cần gửi HTTP request thông thường, không cần biết về X-Road bên dưới.

```
┌──────────────────────────────────────────────────────────────────┐
│                  MÔ HÌNH KẾT NỐI THỰC TẾ                        │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐     │
│  │  Information System (Consumer)                          │     │
│  │                                                         │     │
│  │  // Gọi dịch vụ X-Road như REST thông thường            │     │
│  │  GET http://security-server:80/r1/EE/GOV/RR/rr/         │     │
│  │       getPerson/v1?idCode=38001085718                   │     │
│  │  Headers:                                               │     │
│  │    X-Road-Client: EE/GOV/MTA/e-tax                      │     │
│  │    X-Road-Id: uuid-1234-5678                            │     │
│  └─────────────────────────────────────────────────────────┘     │
│                          │ HTTP (nội bộ)                         │
│                          ▼                                       │
│  ┌─────────────────────────────────────────────────────────┐     │
│  │  Security Server (Consumer Side)                        │     │
│  │  → Xác thực client (kiểm tra X-Road-Client header)      │     │
│  │  → Ký số request bằng Signing Key của EE/GOV/MTA        │     │
│  │  → Tra cứu địa chỉ SS của EE/GOV/RR trong Global Config │     │
│  │  → Thiết lập TLS mutual auth với SS của RR              │     │
│  │  → Gửi request đã ký qua kênh TLS                       │     │
│  └─────────────────────────────────────────────────────────┘     │
│                          │ TLS (Internet)                        │
│                          ▼                                       │
│  ┌─────────────────────────────────────────────────────────┐     │
│  │  Security Server (Provider Side - RR)                   │     │
│  │  → Xác minh TLS cert của SS Consumer                    │     │
│  │  → Xác minh chữ ký số của request                       │     │
│  │  → Kiểm tra ACL: MTA có quyền gọi getPerson không?      │     │
│  │  → Loại bỏ X-Road headers, chuyển tiếp đến IS           │     │
│  └─────────────────────────────────────────────────────────┘     │
│                          │ HTTP (nội bộ)                         │
│                          ▼                                       │
│  ┌─────────────────────────────────────────────────────────┐     │
│  │  Population Register API (Provider IS)                  │     │
│  │  → Nhận request như REST thông thường                   │     │
│  │  → Xử lý nghiệp vụ, trả JSON response                   │     │
│  └─────────────────────────────────────────────────────────┘     │
└──────────────────────────────────────────────────────────────────┘
```

### 6.3.2. Hai mô hình tích hợp REST và SOAP

**Mô hình REST (X-Road v6+):**
```
IS Consumer                Security Server              IS Provider
    │                           │                           │
    │  GET /r1/{service-path}   │                           │
    │  X-Road-Client: ...       │                           │
    │  X-Road-Service: ...      │                           │
    │──────────────────────────►│                           │
    │                           │  [Ký số, TLS, routing]   │
    │                           │──────────────────────────►│
    │                           │                           │  GET /api/...
    │                           │                           │  (X-Road headers đã bị loại bỏ)
    │                           │◄──────────────────────────│
    │◄──────────────────────────│                           │
    │  JSON Response            │                           │
```

**Mô hình SOAP (X-Road v5 và v6):**
```
IS Consumer                Security Server              IS Provider
    │                           │                           │
    │  POST /                   │                           │
    │  Content-Type: text/xml   │                           │
    │  Body: SOAP Envelope      │                           │
    │  (X-Road headers trong    │                           │
    │   SOAP Header element)    │                           │
    │──────────────────────────►│                           │
    │                           │  [Ký số, TLS, routing]   │
    │                           │──────────────────────────►│
    │                           │◄──────────────────────────│
    │◄──────────────────────────│                           │
    │  SOAP Response            │                           │
```

| Tiêu chí             | REST                | SOAP                  |
| -------------------- | ------------------- | --------------------- |
| Định dạng            | JSON / XML / bất kỳ | XML bắt buộc          |
| Mô tả dịch vụ        | OpenAPI 3.0         | WSDL                  |
| Thay đổi IS Provider | Không cần (as-is)   | Cần thêm SOAP wrapper |
| Phiên bản X-Road     | v6+                 | v5, v6                |
| Phổ biến hiện tại    | Đang tăng           | Legacy                |

### 6.3.3. Service Registry và Service Discovery

Mọi dịch vụ trên X-Road đều có thể được khám phá tự động qua Metadata Protocol:

```
Bước 1: Liệt kê tất cả thành viên trong hệ sinh thái
GET http://security-server/r1/EE/listClients
→ Trả về: danh sách tất cả INSTANCE/CLASS/MEMBER/SUBSYSTEM

Bước 2: Liệt kê dịch vụ của một subsystem
GET http://security-server/r1/EE/GOV/RR/rr/listMethods
→ Trả về: danh sách tất cả service codes

Bước 3: Lấy mô tả dịch vụ REST
GET http://security-server/r1/EE/GOV/RR/rr/getOpenAPI?serviceCode=getPerson
→ Trả về: OpenAPI 3.0 spec (JSON/YAML)

Bước 4: Lấy mô tả dịch vụ SOAP
GET http://security-server/r1/EE/GOV/RR/rr/getWsdl?serviceCode=getPerson
→ Trả về: WSDL document
```

**Ý nghĩa:** Không cần tài liệu API riêng — mọi thứ đều có thể khám phá tự động qua X-Road. Đây là nền tảng cho việc tích hợp tự động giữa các hệ thống.

### 6.3.4. Ma trận phụ thuộc dữ liệu giữa các hệ thống

Bảng dưới thể hiện hệ thống nào phụ thuộc dữ liệu từ hệ thống nào qua X-Road:

| Consumer ↓ / Provider → | RR (Dân cư)               | ÄR (Doanh nghiệp)            | MTA (Thuế) | TIS (Y tế)   | PPA (Cảnh sát)       | Maanteeamet             |
| ----------------------- | ------------------------- | ---------------------------- | ---------- | ------------ | -------------------- | ----------------------- |
| MTA (Tax Board)         | ✓ Thông tin cá nhân       | ✓ Vai trò doanh nghiệp       | —          | —            | —                    | —                       |
| SKA (Bảo hiểm)          | ✓ Thông tin cá nhân       | ✓ Thông tin sử dụng lao động | ✓ Thu nhập | —            | —                    | —                       |
| Hospital IS             | ✓ Xác minh bệnh nhân      | —                            | —          | ✓ Hồ sơ y tế | —                    | —                       |
| Banking System          | ✓ Xác minh danh tính      | ✓ Thông tin pháp lý          | —          | —            | ✓ Trạng thái giấy tờ | —                       |
| Police IS               | ✓ Danh tính lái xe        | —                            | —          | —            | —                    | ✓ Phương tiện, bằng lái |
| Court System            | ✓ Thông tin cá nhân       | ✓ Thông tin doanh nghiệp     | —          | —            | ✓ Hồ sơ tội phạm     | —                       |
| ÄR (Business Reg.)      | ✓ Xác minh người sáng lập | —                            | —          | —            | —                    | —                       |

### 6.3.5. Monitoring và Operational Visibility

X-Road cung cấp khả năng giám sát ở nhiều cấp độ:

**Cấp Security Server (tổ chức):**
- Xem log tất cả request/response đã xử lý.
- Thống kê số lượng giao dịch theo dịch vụ, theo thời gian.
- Cảnh báo khi Security Server gặp lỗi kết nối.
- Kiểm tra trạng thái chứng chỉ (sắp hết hạn, đã thu hồi).

**Cấp X-Road Operator (toàn hệ sinh thái):**
- **Environmental Monitoring:** Thu thập metrics từ tất cả Security Server.
- **Operational Monitoring:** Thống kê số lượng request theo từng dịch vụ, thành viên.
- Phát hiện Security Server ngừng hoạt động.
- Báo cáo SLA cho toàn hệ sinh thái.

**Cấp công dân (Data Tracker):**
```
Công dân đăng nhập vào eesti.ee
    │
    ▼
Data Tracker (Andmejälgija)
    │
    ├── Xem danh sách: ai đã truy cập dữ liệu của tôi?
    │   - 2024-03-15 10:23: Tax Board (MTA) truy vấn thu nhập
    │   - 2024-03-10 09:15: Hospital Tartu truy vấn hồ sơ y tế
    │   - 2024-02-28 14:30: Swedbank truy vấn thông tin cá nhân
    │
    └── Báo cáo truy cập bất thường (nếu có)
```

**Ý nghĩa:** Minh bạch hoàn toàn — công dân biết chính xác ai đã truy cập dữ liệu của mình và khi nào. Đây là yếu tố then chốt tạo niềm tin vào hệ thống.
