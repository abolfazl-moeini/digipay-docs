# مستندات احراز هویت و امنیت (Authentication & Security)

برای استفاده از تمامی وب‌سرویس‌های دیجی‌پی، لازم است ابتدا فرآیند احراز هویت را انجام داده و یک توکن امنیتی معتبر (Bearer Token) دریافت کنید. تمامی درخواست‌های بعدی به سیستم دیجی‌پی باید به همراه این توکن در هدر ارسال شوند.

---

## ۱. آدرس‌های پایه وب‌سرویس‌ها (Base URLs)

دیجی‌پی دو محیط مجزا برای توسعه‌دهندگان ارائه می‌دهد:

*   **محیط تست و یکپارچه‌سازی (Staging):**
    `https://uat.mydigipay.info/digipay/api`
*   **محیط عملیاتی و واقعی (Live):**
    `https://api.mydigipay.com/digipay/api`

> [!WARNING]
> از آدرس‌های محیط تست فقط برای انجام تست‌های اولیه و سناریوهای آزمایشی استفاده کنید. اطلاعات تراکنش‌های واقعی نباید در این محیط ارسال شوند.

---

## ۲. هدر احراز هویت پایه (Basic Authorization)

برای فراخوانی وب‌سرویس دریافت توکن، به دو مقدار کلیدی زیر نیاز دارید که توسط پشتیبانی دیجی‌پی در اختیارتان قرار می‌گیرد:
1.  `client_id` (شناسه کلاینت)
2.  `client_secret` (رمز کلاینت)

این دو مقدار باید با کاراکتر دو نقطه `:` ترکیب شده و به فرمت **Base64** رمزگذاری شوند:

$$\text{Combined String} = \text{client\_id} : \text{client\_secret}$$

### مثال نحوه تولید هدر:
فرض کنید اطلاعات کلاینت شما به شرح زیر باشد:
*   `client_id`: `iuyriwy88`
*   `client_secret`: `jhs65dfg`

رشته ترکیبی شما به صورت زیر خواهد بود:
`iuyriwy88:jhs65dfg`

پس از تبدیل این رشته به فرمت Base64 (مثلاً با استفاده از وب‌سایت‌های کدگذاری یا دستور لینوکس)، مقدار زیر حاصل می‌شود:
`aXV5cml3eTg4OmpoczY1ZGZn`

این مقدار باید در هدر درخواست دریافت توکن به شکل زیر قرار گیرد:
```http
Authorization: Basic aXV5cml3eTg4OmpoczY1ZGZn`
```

---

## ۳. وب‌سرویس دریافت توکن (OAuth Token Endpoint)

از این متد برای دریافت Access Token اولیه استفاده می‌شود.

*   **آدرس متد (Endpoint):** `oauth/token`
*   **متد ارسال (HTTP Method):** `POST`
*   **نوع فرمت بدنه (Body Format):** `form-data` (یا `multipart/form-data`)

### فیلدهای بدنه درخواست (Request Body)

| نام پارامتر | نوع داده | اجباری | مثال | توضیحات |
| :--- | :---: | :---: | :--- | :--- |
| **`username`** | `string` | **بله** | `sampleUserName` | نام کاربری پنل پذیرنده دیجی‌پی |
| **`password`** | `string` | **بله** | `samplePassword` | رمز عبور پنل پذیرنده دیجی‌پی |
| **`grant_type`** | `string` | **بله** | `password` | همواره مقدار ثابت `password` خواهد بود |

### نمونه کد درخواست (cURL)

```bash
curl --location --request POST 'https://uat.mydigipay.info/digipay/api/oauth/token' \
--header 'Authorization: Basic aXV5cml3eTg4OmpoczY1ZGZn' \
--form 'username="sampleUserName"' \
--form 'password="samplePassword"' \
--form 'grant_type="password"'
```

---

## ۴. پاسخ وب‌سرویس (Response)

### پاسخ موفق (HTTP 200 OK)

در صورت صحت مشخصات ارسالی، سیستم دیجی‌پی اطلاعات توکن را در قالب یک پاسخ JSON ارسال خواهد کرد. فیلد `expires_in` مدت زمان اعتبار توکن (به ثانیه) را مشخص می‌کند (معمولاً ۳۵۹۹ ثانیه یا ۱ ساعت).

#### ساختار پارامترهای پاسخ موفق (Response Fields)

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`access_token`** | `string` | توکن اصلی JWT که باید در تمامی فراخوانی‌های بعدی در هدر تراکنش‌ها قرار گیرد. |
| **`token_type`** | `string` | نوع توکن که همواره برابر با `bearer` است. |
| **`refresh_token`** | `string` | توکن تمدیدکننده که جهت دریافت توکن جدید بدون نیاز به ارسال نام کاربری و رمز استفاده می‌شود. |
| **`expires_in`** | `int` | مدت زمان انقضای توکن اصلی به ثانیه (مثلاً ۳۵۹۹). |
| **`scope`** | `string` | مجوزها و سطح دسترسی‌های پذیرنده در سیستم دیجی‌پی. |
| **`jti`** | `string` | شناسه منحصر‌به‌فرد توکن امنیتی صادر شده. |

#### نمونه JSON پاسخ موفق

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOiJzYW1wbGVEZWFsZXIiLCJzY29wZSI6WyJVU0VSX1dBTExFVF9CVVNJTkVTU19JTlRFR1JBVElPTiJdLCJleHAiOjE3NzE2NTYzNDF9.xxxx",
  "token_type": "bearer",
  "refresh_token": "G9yaXRpZXMiOiItMTAxLDAsLTEsLTI1MSMsYXV0aG9yaXR5X2xpc3R4eHh4",
  "expires_in": 3599,
  "scope": "USER WALLET_BUSINESS_INTEGRATION BUSINESS_API_test Permission_Test",
  "jti": "RkuR_-p7mSP4VJzYrxZpRvGI5ww"
}
```

### پاسخ ناموفق (HTTP 401 Unauthorized)
در صورتی که هر یک از مقادیر Client ID / Client Secret، نام کاربری یا رمز عبور نامعتبر یا نادرست باشد، سیستم کد وضعیت **۴۰۱** صادر خواهد کرد.

---

## ۵. استفاده از Access Token در فراخوانی سرویس‌ها

پس از دریافت توکن، باید در تمام درخواست‌های بعدی به سیستم دیجی‌پی، این توکن را به همراه پیشوند **`Bearer`** در هدر **`Authorization`** قرار دهید.

### مثال استفاده از توکن در هدر:
```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx
```

> [!IMPORTANT]
> در صورتی که زمان توکن اصلی (`expires_in`) منقضی شود، فراخوانی وب‌سرویس‌ها با خطای **۴۰۱** مواجه خواهد شد. در این صورت، پذیرنده باید با استفاده از وب‌سرویس تمدید توکن و ارسال `refresh_token`، توکن جدید دریافت کند یا فرآیند احراز هویت با نام کاربری و رمز را مجدداً تکرار نماید.
