# ULink B2B Platform - Playwright E2E & API Test Automation Suite

[![Playwright](https://img.shields.io/badge/Framework-Playwright%20v1.60-green?logo=playwright&logoColor=white&style=flat-square)](https://playwright.dev/)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript%20v5-blue?logo=typescript&logoColor=white&style=flat-square)](https://www.typescriptlang.org/)
[![Directus](https://img.shields.io/badge/Headless%20CMS-Directus%20v11-orange?logo=directus&logoColor=white&style=flat-square)](https://directus.io/)
[![Redis](https://img.shields.io/badge/Cache-Redis-red?logo=redis&logoColor=white&style=flat-square)](https://redis.io/)
[![Mailpit](https://img.shields.io/badge/Email-Mailpit-blueviolet?style=flat-square)](#)

Dự án này là một **bộ giải pháp kiểm thử tự động toàn diện (End-to-End & API Test Suite)** được xây dựng bằng **Playwright & TypeScript**, tích hợp trực tiếp với **Redis** và **Mailpit API**. Bộ test được thiết kế chuyên biệt nhằm kiểm chứng **chức năng nghiệp vụ B2B, bảo mật phân quyền (RBAC), an toàn thông tin (Security Penetration)** và **hiệu năng (Performance)** cho nền tảng thương mại điện tử **ULink B2B Platform** (sử dụng Directus Headless CMS backend và Next.js frontend).

Tài liệu này chi tiết hóa các kịch bản kiểm thử, kiến trúc mã nguồn và các kỹ thuật nâng cao được áp dụng, làm cơ sở chứng minh năng lực thiết kế hệ thống kiểm thử tự động chất lượng cao (production-ready) cho các nhà tuyển dụng.

---

## 🎯 Bối Cảnh Dự Án & Mục Tiêu Kỹ Thuật

Hệ thống **ULink B2B Platform** đòi hỏi tính toàn vẹn dữ liệu cực kỳ khắt khe: cô lập dữ liệu giữa các khách hàng doanh nghiệp chéo nhau (Multi-tenant isolation), kiểm soát vai trò nghiêm ngặt (Administrator, Sales, Editor, Customer) và đảm bảo các endpoint tùy biến (Custom endpoints) hoạt động ổn định dưới tải cao.

Mục tiêu cốt lõi của bộ test tự động này là:
1. **Kiểm thử An toàn thông tin & Phòng thủ (Security Penetration Testing):** Thực hiện các cuộc tấn công giả lập như SQL Injection, Stored XSS, JWT Attacks (Signature Tampering, None Algorithm), Mass Assignment, Privilege Escalation, và Broken Function Level Authorization (BFLA) ngay trên tầng API để đảm bảo hệ thống không bị khai thác lỗ hổng.
2. **Kiểm chứng Phân quyền Dữ liệu Chéo (IDOR & Data Isolation):** Xác thực ranh giới bảo mật cấp dòng (Row-Level Security). Đảm bảo khách hàng A không thể xem/sửa thông tin profile, đơn hàng, hóa đơn, công nợ hoặc lịch giao hàng của khách hàng B.
3. **Kiểm thử Vòng đời Xác thực & Lockout (Auth Lifecycle & Brute Force Defense):** Kiểm tra tính đúng đắn của cơ chế Refresh Token Rotation, Session Invalidation sau logout/reset password, và các kịch bản khóa tài khoản tự động (Lockout) khi nhập sai mật khẩu liên tục cũng như tự động mở khóa sau thời gian quy định.
4. **Kiểm tra Hiệu năng & Cache Latency (Redis Performance Integration):** Đo đạc độ trễ phản hồi của API tra cứu SKU sản phẩm, đảm bảo thời gian phản hồi cache hit qua Redis luôn đạt chuẩn `< 50ms`.
5. **Kiểm thử E2E Giao diện (UI E2E Flows):** Đảm bảo luồng nghiệp vụ mua hàng B2B (Đăng nhập -> Tìm kiếm SKU -> Giỏ hàng Quick Order -> Gửi yêu cầu RFQ) hoạt động mượt mà trên nhiều trình duyệt khác nhau.

---

## 📂 Kiến Trúc Mã Nguồn & Cấu Trúc Thư Mục

Dự án áp dụng mô hình **Page Object Model (POM)** đối với UI testing, tách biệt cấu hình, dữ liệu kiểm thử (Data-Driven Testing) và tận dụng tối đa sức mạnh của Playwright API Testing để kiểm thử tích hợp:

```text
ulink/
├── tests/
│   ├── api/                                  # Bộ kịch bản kiểm thử API tích hợp & bảo mật
│   │   ├── auth-api.spec.ts                  # Luồng Auth, Đăng ký B2B, Token Lifecycle & Lockout
│   │   ├── auth-security.spec.ts             # API Penetration (SQLi, XSS, IDOR, JWT Attacks, BFLA)
│   │   ├── directus-content.spec.ts          # CRUD & RBAC trên Collection nội dung của Editor
│   │   ├── directus-governance.spec.ts       # Folder, File, Comment CRUD & Media Retention Policy
│   │   ├── directus-security-boundaries.spec.ts # Kiểm tra chặn vai trò không phải Admin cấu hình hệ thống
│   │   ├── directus-system-utils.spec.ts     # Các API tiện ích hệ thống (Ping, Info, Hash, Cache Clear)
│   │   ├── newsletter.spec.ts                # Đăng ký nhận tin & RBAC trên newsletter_subscribers
│   │   └── portal-api.spec.ts                # Custom API B2B (SKU Redis, RFQ Lifecycle, Data Isolation)
│   └── ui/                                   # Bộ kịch bản kiểm thử giao diện End-to-End
│       ├── login.spec.ts                     # UI Đăng nhập, Validation, Ẩn/hiện password, Lockout UI
│       ├── newsletter.spec.ts                # Đăng ký nhận tin & Validation form
│       ├── password-flow.spec.ts             # Luồng Reset & Change Password qua Email Link
│       ├── register.spec.ts                  # Đăng ký khách hàng mới & Password Policy check
│       ├── rfq.spec.ts                       # UI RFQ, Giỏ hàng Quick Order, Chống trùng (Idempotency)
│       └── rfq-history.spec.ts               # UI Lịch sử RFQ, Bộ lọc trạng thái, cô lập dữ liệu UI
├── pages/                                    # Quản lý Page Objects (UI testing)
│   ├── login.page.ts                         # Page Object cho trang đăng nhập
│   └── ...
├── playwright.config.js                      # Cấu hình Playwright (Projects, Reporters, Global setup)
├── package.json                              # Khai báo dependencies (Playwright, ioredis...)
└── README.md                                 # Tài liệu này
```

---

## 📝 Ma Trận Kịch Bản Kiểm Thử & Phân Tích Kỹ Thuật

Bộ test bao gồm **8 Test Suite API** và **6 Test Suite UI**, tích hợp các kiểm thử bảo mật nâng cao:

### 1. Bộ kiểm thử API (Integration & Security API Suite)

| Test Suite | Phạm Vi Kiểm Thử | Số kịch bản | Kỹ Thuật Kiểm Thử Nổi Bật |
| :--- | :--- | :---: | :--- |
| **Auth API & Lockout**<br>`auth-api.spec.ts` | Đăng ký B2B 2 bước, Đăng nhập chéo vai trò, Token Rotation, Lockout chéo giữa các luồng thay đổi mật khẩu và mở khóa tự động. | 35+ TCs | **Mailpit API Integration** (đọc code từ hòm thư ảo), Token Rotation tracking, Lockout Timer validation thông qua Redis. |
| **API Security Penetration**<br>`auth-security.spec.ts` | Tấn công bảo mật giả lập trên API nhằm khai thác lỗi hệ thống. | 18+ TCs | **Penetration Testing**: Injection (SQLi, Stored XSS), IDOR/BOLA (đọc/ghi profile chéo), JWT Attacks (Signature Tampering, "none" alg), Mass Assignment, BFLA. |
| **Directus RBAC Content**<br>`directus-content.spec.ts` | Quyền tạo/sửa/xóa bài viết, bản dịch ngôn ngữ, tài liệu, danh mục sản phẩm, SKU và regional hubs của vai trò Editor. | 11 TCs | **Multi-role Permission Testing**: Đối sánh hành vi của Editor (CRUD), Sales/Customer (Chỉ đọc hoặc bị chặn), Anonymous (Chỉ đọc bài viết published). |
| **Governance & Media**<br>`directus-governance.spec.ts` | Quản lý tài nguyên, cấu hình thời hạn lưu giữ media (Retention Queue), ghi nhận lịch sử thay đổi (Audit Logging) và Versioning. | 6 TCs | CRUD Folders, Files, Comments; kích hoạt API Soft-delete và kiểm tra trạng thái lưu giữ 7 ngày trong bảng `media_retention`. |
| **Security Boundaries**<br>`directus-security-boundaries.spec.ts` | Bảo vệ tài nguyên hệ thống cấu hình lõi (Settings, Fields, Collections). | 5 TCs | Xác thực ranh giới bảo mật nghiêm ngặt: chỉ Admin được phép thay đổi cấu hình hệ thống, chặn hoàn toàn Editor/Sales/Customer/Visitor. |
| **System Utilities**<br>`directus-system-utils.spec.ts` | Tiện ích máy chủ và công cụ băm/xóa cache. | 6 TCs | Kiểm tra xác thực IP ping, xem info máy chủ, tạo/xác thực hash string trực tiếp qua API, xóa cache hệ thống (`utils/cache/clear`). |
| **Newsletter API**<br>`newsletter.spec.ts` | Đăng ký nhận tin tức từ frontend API route đến collection Directus. | 7 TCs | Next.js API Route integration, định dạng email validation, kiểm tra trùng lặp (409 Conflict), chặn phân quyền lấy danh sách email nhận tin. |
| **Portal Custom API**<br>`portal-api.spec.ts` | Tra cứu SKU sản phẩm, đo độ trễ Redis cache, gửi RFQ qua Next.js API, cập nhật trạng thái vòng đời RFQ bởi Sales, cô lập dữ liệu. | 16+ TCs | **Redis Latency Measurement** (so sánh Cache Hit/Miss), RFQ State machine testing (Draft -> Quoted -> Won/Lost), Row-Level Isolation (Orders, Invoices, Deliveries). |

### 2. Bộ kiểm thử giao diện (UI E2E Suite)

| Test Suite | Phạm Vi Kiểm Thử | Số kịch bản | Kỹ Thuật Kiểm Thử Nổi Bật |
| :--- | :--- | :---: | :--- |
| **UI Login & Validation**<br>`login.spec.ts` | Form đăng nhập giao diện, kiểm tra bắt lỗi định dạng email, mật khẩu trống, ẩn/hiện mật khẩu, khóa tài khoản trên UI. | 8 TCs | Form validation checks, CSS selectors, visibility assertions, suspended UI feedback. |
| **UI Register & Password Policy**<br>`register.spec.ts` | Đăng ký doanh nghiệp mới trên UI, kiểm tra quy tắc độ mạnh mật khẩu (chữ hoa, chữ thường, số, ký tự đặc biệt), mật khẩu khớp. | 6 TCs | Client-side validation message assertions, dynamic registration data generation. |
| **UI Forgot & Reset Password**<br>`password-flow.spec.ts` | Quy trình khôi phục mật khẩu E2E: Yêu cầu liên kết -> Mailpit link -> Đặt lại mật khẩu mới -> Đăng nhập lại. | 6 TCs | **Browser Context Isolation** (chạy hai phiên trình duyệt đồng thời để kiểm tra cơ chế khóa chéo giữa Session cũ và mới). |
| **UI RFQ & Quick Order**<br>`rfq.spec.ts` | Quy trình gửi báo giá (RFQ) từ khách hàng và khách vãng lai, kiểm tra cơ chế chống spam và gửi trùng lặp. | 8 TCs | **Idempotency Key validation** (nhấp nút gửi 2 lần liên tục để đảm bảo chỉ có 1 yêu cầu được tạo), Rate Limit UI warning verification. |
| **UI RFQ History Portal**<br>`rfq-history.spec.ts` | Hiển thị và tìm kiếm yêu cầu báo giá của khách hàng, lọc theo trạng thái/thời gian, hiển thị modal chi tiết, bảo mật dữ liệu. | 5 TCs | **API Mocking** (đối sánh dữ liệu Mock với UI Table), Search bar debounce check, Cross-account isolation check (đảm bảo không bị lộ lịch sử). |
| **UI Newsletter Sign-up**<br>`newsletter.spec.ts` | Đăng ký nhận tin tức ở Footer trang web, validate hiển thị thông báo thành công/lỗi trùng lặp. | 3 TCs | Footer element visibility, validation message matching. |

---

## 🚀 Kỹ Thuật Kiểm Thử Nâng Cao Đã Áp Dụng (Advanced Testing Engineering)

Để tăng độ bao phủ và chất lượng của bộ kiểm thử tự động, tôi đã triển khai các giải pháp lập trình kiểm thử chuyên nghiệp sau:

### 1. Vượt qua Rate Limit của Directus bằng cách xoay vòng Header
Trong quá trình chạy test API song song với số lượng request lớn, Directus sẽ kích hoạt cơ chế chống spam và trả về mã lỗi `429 Too Many Requests`. 
*   **Giải pháp:** Tôi đã thiết kế hàm trung gian `requestJson` tự động sinh địa chỉ IP giả lập ngẫu nhiên và chèn vào header `x-forwarded-for`:
    ```typescript
    const randomIp = `192.168.12.${Math.floor(Math.random() * 254) + 1}`;
    const requestHeaders = {
      'Accept': 'application/json',
      'x-forwarded-for': randomIp,
      ...headers
    };
    ```
*   **Kết quả:** Bộ test chạy song song mượt mà trên CI/CD mà không gặp bất kỳ lỗi nghẽn hoặc bị chặn IP từ phía Directus API.

### 2. Tích hợp Mailpit API để tự động hóa kiểm tra Email
Với các kịch bản như gửi liên kết đặt lại mật khẩu hoặc thông báo chào mừng thành viên mới, hệ thống gửi email qua cổng SMTP ảo Mailpit.
*   **Giải pháp:** Sử dụng Playwright `APIRequestContext` gửi request trực tiếp đến endpoint REST API của Mailpit (`/api/v1/messages`) để tìm email mới nhất gửi tới địa chỉ đích, trích xuất mã token hoặc link kích hoạt:
    ```typescript
    const mailpitRes = await request.get(`${MAILPIT_URL}/api/v1/messages`);
    const data = await mailpitRes.json();
    const latestEmail = data.messages[0];
    const emailBody = latestEmail.text || latestEmail.html;
    // Sử dụng Regex để trích xuất link token đặt lại mật khẩu
    const resetLink = emailBody.match(/https?:\/\/[^\s]+/)[0];
    ```
*   **Kết quả:** Cho phép tự động hóa hoàn toàn các luồng test End-to-End liên quan đến xác thực qua email mà không cần mock dữ liệu tại database.

### 3. Kiểm thử hiệu năng Cache Latency trực tiếp qua Redis
Yêu cầu phi chức năng (NFR-02) đặt ra là API tra cứu SKU sản phẩm phải có thời gian phản hồi dưới 50ms nhờ có Redis cache.
*   **Giải pháp:** Tích hợp thư viện `ioredis` trong Playwright test script:
    1. Gửi request lần đầu (Cache Miss): Ghi nhận thời gian phản hồi.
    2. Đọc trực tiếp từ Redis để kiểm tra khóa cache tương ứng có được tạo hay chưa (`GET ulink:products:sku:...`).
    3. Gửi request lần hai (Cache Hit): Đo đạc thời gian phản hồi bằng `performance.now()` và assert giá trị `< 50ms`.
    4. Xóa cache hệ thống bằng cách gọi API `/utils/cache/clear` và kiểm tra khóa trong Redis đã biến mất hay chưa để xác thực luồng Cache Invalidation.

### 4. Kiểm thử Bảo mật & Phòng thủ API chuyên sâu
Không chỉ dừng lại ở kiểm thử hộp đen (Black-box testing) giao diện, bộ test này tập trung cao độ vào việc rà quét lỗi bảo mật mức API:
*   **JWT Attack Vectors:** Giả lập các cuộc tấn công thay đổi chữ ký JWT (Signature Tampering) hoặc gửi token sử dụng thuật toán `"alg": "none"` để đảm bảo Directus Backend từ chối truy cập (trả về 401 Unauthorized) theo đúng chuẩn bảo mật OWASP.
*   **BOLA/IDOR Defense:** Kiểm thử bằng cách sử dụng token của `Customer A` gửi yêu cầu xem hoặc chỉnh sửa tài nguyên có ID thuộc về `Customer B`. Test suite khẳng định backend trả về lỗi `403 Forbidden` hoặc `404 Not Found` chứ không làm lộ thông tin chéo.
*   **Mass Assignment Protection:** Gửi các trường ẩn như `"role": "admin_role_id"` trong request body khi tự đăng ký tài khoản khách hàng mới. Bộ test kiểm tra xem hệ thống có loại bỏ trường này hoặc chặn đăng ký hay không (đảm bảo user mới tạo luôn chỉ có role `Customer` ở trạng thái `inactive`).

---

## 🛠️ Hướng Dẫn Vận Hành & Chạy Kiểm Thử

### 1. Yêu cầu môi trường ban đầu
*   **Node.js** phiên bản 18 trở lên.
*   Dự án backend Directus và frontend Next.js đã được khởi chạy (cấu hình địa chỉ trong biến môi trường hoặc mặc định sử dụng IP server staging).

### 2. Cài đặt các thư viện phụ thuộc
Cài đặt toàn bộ package cần thiết và các trình duyệt đi kèm của Playwright:
```bash
npm install
npx playwright install --with-deps
```

### 3. Thực thi kiểm thử bằng Command Line

*   **Chạy toàn bộ kịch bản kiểm thử (Chế độ Headless):**
    ```bash
    npm run test
    ```
    *(Tương đương lệnh: `npx playwright test`)*

*   **Chạy ở chế độ giao diện UI (UI Mode - Tiện để debug và demo kịch bản):**
    ```bash
    npm run test:ui
    ```
    *(Tương đương lệnh: `npx playwright test --ui`)*

*   **Chạy riêng bộ kiểm thử API:**
    ```bash
    npx playwright test tests/api/
    ```

*   **Chạy riêng bộ kiểm thử UI:**
    ```bash
    npx playwright test tests/ui/
    ```

*   **Xem báo cáo kết quả kiểm thử dưới dạng HTML:**
    ```bash
    npm run test:report
    ```
    *(Tương đương lệnh: `npx playwright show-report`)*

---

## 🚀 Tích Hợp Continuous Integration (CI/CD)

Dự án được cấu hình sẵn để tự động chạy kiểm thử trong quy trình phát triển liên tục (CI/CD) thông qua **GitHub Actions**. File cấu hình `.github/workflows/playwright.yml` tự động kích hoạt bộ test hồi quy (Regression Test) mỗi khi có hoạt động `push` hoặc tạo `pull request` lên nhánh chính:

```yaml
name: Playwright Regression Tests
on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]
jobs:
  test:
    timeout-minutes: 30
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: 18
        cache: 'npm'
        
    - name: Install dependencies
      run: npm ci
      
    - name: Install Playwright Browsers
      run: npx playwright install --with-deps
      
    - name: Run Playwright Tests
      run: npx playwright test
      env:
        DIRECTUS_URL: ${{ secrets.DIRECTUS_URL }}
        NEXT_PUBLIC_SITE_URL: ${{ secrets.NEXT_PUBLIC_SITE_URL }}
        REDIS_HOST: ${{ secrets.REDIS_HOST }}
        MAILPIT_URL: ${{ secrets.MAILPIT_URL }}
        
    - uses: actions/upload-artifact@v4
      if: ${{ !cancelled() }}
      with:
        name: playwright-report
        path: playwright-report/
        retention-days: 14
```

---
*Tài liệu được cập nhật và bảo trì liên tục bởi đội ngũ QA Automation.*
