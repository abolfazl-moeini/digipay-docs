# مستندات عودت وجه، لغو و پیگیری بازگشت خرید (Refund & Reverse)

در صورت انصراف کاربر از خرید، عدم تأمین کالا توسط پذیرنده یا خرابی کالا، پذیرنده می‌تواند وجه پرداختی را به حساب خریدار بازگرداند. این فرآیند به سه وب‌سرویس تقسیم می‌شود:
1.  **لغو تراکنش و بازگشت آنی (Manual Reverse):** مخصوص درگاه مستقیم شتابی و کیف پول (DPG/IPG) در بازه زمانی کوتاه (زیر ۲۵ دقیقه).
2.  **استرداد وجه خرید (Refund):** عودت وجه تراکنش‌های تکمیل شده در هر زمان.
3.  **پیگیری و استعلام وضعیت عودت وجه (Refund Inquiry):** استعلام وضعیت تراکنش عودت داده شده.

---

## ۱. لغو تراکنش و بازگشت وجه دستی (Manual Reverse)

این متد برای مواقعی کاربرد دارد که پذیرنده بلافاصله پس از تایید تراکنش (Verify)، تصمیم به لغو تراکنش و بازگشت پول به خریدار می‌گیرد.

> [!IMPORTANT]
> *   این متد فقط در بازه زمانی **کمتر از ۲۵ دقیقه** پس از تایید (Verify) تراکنش قابل فراخوانی است.
> *   این امکان صرفاً برای پرداخت‌های انجام شده از طریق **IPG (درگاه شتابی)** و **DPG (درگاه مستقیم)** فعال بوده و برای سایر ابزارها در حال حاضر ارائه نمی‌شود.
> *   به ازای هر تراکنش خرید، پذیرنده فقط می‌تواند یکی از فرآیندهای `reverse` یا `refund` را اجرا کند و اجرای همزمان هر دو غیرمجاز است.

*   **آدرس متد (Endpoint):** `digipay/api/reverse`
*   **متد ارسال (HTTP Method):** `POST`
*   **نوع فرمت بدنه (Body Format):** `application/json; charset=UTF-8`

### پارامترهای کوئیری (Query Parameters)

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`type`** | `int` | نوع تراکنش خرید اولیه (مثلاً `0` برای IPG) |

### هدرهای درخواست (Request Headers)

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx
Content-Type: application/json; charset=UTF-8
```

### فیلدهای بدنه درخواست لغو (Request Body Fields)

| نام فیلد | نوع داده | اجباری | توضیحات |
| :--- | :---: | :---: | :--- |
| **`purchaseTrackingCode`** | `String` | **بله** | کد پیگیری دیجی‌پی تراکنش خرید اصلی |
| **`providerId`** | `String` | **بله** | شناسه خرید یکتا سمت سیستم پذیرنده |

### نمونه کد درخواست لغو دستی (cURL Example)

```bash
curl --location --request POST 'https://uat.mydigipay.info/digipay/api/reverse?type=0' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx' \
--header 'Content-Type: application/json' \
--data-raw '{
    "purchaseTrackingCode": "571*********98",
    "providerId": "{{purchaseProviderId}}"
}'
```

### نمونه پاسخ لغو دستی موفق (Response Example)

```json
{
  "trackingCode": "571000000098",
  "providerId": "{{purchaseProviderId}}",
  "rrn": "56547774478",
  "maskedPan": "502229******1234",
  "amount": "56547774478",
  "paymentGateway": 0,
  "result": {
    "status": 0,
    "message": "عملیات با موفقیت انجام شد",
    "level": "INFO"
  }
}
```

---

## ۲. وب‌سرویس بازگشت خرید و استرداد وجه (Refund Purchase)

برای عودت تراکنش‌هایی که از زمان خرید آن‌ها بیش از ۲۵ دقیقه گذشته است و یا در خریدهای اعتباری و اقساطی انجام شده‌اند، باید از وب‌سرویس ریفاند استفاده شود.

*   **آدرس متد (Endpoint):** `digipay/api/refunds`
*   **متد ارسال (HTTP Method):** `POST`
*   **نوع فرمت بدنه (Body Format):** `application/json; charset=UTF-8`

### پارامترهای کوئیری (Query Parameters)

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`type`** | `int` | نوع تراکنش خرید اولیه (مثلاً `11` برای کیف پول یا `5` برای اعتبار) |

### فیلدهای بدنه درخواست بازگشت خرید (Request Body Fields)

| نام فیلد | نوع داده | اجباری | توضیحات |
| :--- | :---: | :---: | :--- |
| **`providerId`** | `String` | **بله** | یک شناسه یکتا تولید شده توسط پذیرنده برای این درخواست عودت (نباید با شناسه خرید اصلی یکسان باشد) |
| **`amount`** | `Long` | **بله** | مبلغی که می‌خواهید به خریدار عودت داده شود به ریال (می‌تواند کمتر یا مساوی کل مبلغ خرید باشد) |
| **`saleTrackingCode`** | `String` | **بله** | کد پیگیری دیجی‌پی تراکنش خرید اصلی (`trackingCode`) |

### نمونه کد درخواست عودت وجه (cURL Example)

```bash
curl --location --request POST 'https://uat.mydigipay.info/digipay/api/refunds?type=0' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx' \
--header 'Content-Type: application/json' \
--data-raw '{
    "providerId": "1592502763000",
    "amount": 7471288365484,
    "saleTrackingCode": "5239470511667728782510"
}'
```

### نمونه پاسخ استرداد وجه موفق (Response Example)

```json
{
  "trackingCode": "571000000098",
  "result": {
    "title": "SUCCESS",
    "status": 0,
    "message": "عملیات با موفقیت انجام شد",
    "level": "INFO"
  }
}
```

---

## ۳. وب‌سرویس پیگیری و استعلام وضعیت عودت وجه (Refund Inquiry)

به دلیل ماهیت ناهمگام (Async) بعضی از روش‌های عودت بانکی، پذیرنده باید امکان پیگیری و استعلام تراکنش‌های عودت را داشته باشد.

*   **آدرس متد (Endpoint):** `digipay/api/refunds/{InquiryId}`
*   **متد ارسال (HTTP Method):** `POST`
*   **نوع فرمت بدنه (Body Format):** بدون نیاز به بدنه (پارامترها در مسیر ارسال می‌شوند)

> [!NOTE]
> متغیر `{InquiryId}` در مسیر آدرس، باید با شناسه عودت دیجی‌پی (`trackingCode` برگشت داده شده در ریفاند) یا `providerId` درخواست ریفاند جایگزین شود.

### پارامترهای کوئیری (Query Parameters)

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`type`** | `int` | نوع تراکنش عودت (بر اساس درگاه اصلی تراکنش) |

### پاسخ وب‌سرویس پیگیری عودت (Response Fields)

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`providerId`** | `String` | شناسه درخواستی ریفاند سمت پذیرنده |
| **`trackingCode`** | `String` | کد پیگیری تراکنش ریفاند دیجی‌پی |
| **`status`** | `Integer` | وضعیت فعلی ریفاند در سیستم: `0` (موفق)، `1` (ناموفق)، `2` (نامشخص/نیاز به پیگیری مجدد) |
| **`resultCode`** | `Integer` | کد عددی خطای فنی در صورت برخورد فرآیند با خطا |
| **`transferDate`** | `String` | تاریخ و زمان انتقال وجه عودت به صورت برچسب زمانی Epoch به میلی‌ثانیه |
| **`destinationType`** | `Integer` | نوع مقصد عودت وجه: `0` (کارت بانکی)، `1` (شبا IBAN)، `2` (کیف پول)، `3` (اعتبار) |
| **`destination`** | `String` | شماره شبا یا کارت ماسک شده مقصد در صورت واریز کارت یا شبا |
| **`result.status`** | `Integer` | وضعیت استعلام درگاه (`0` یعنی موفق) |
| **`result.message`** | `String` | پیام توصیفی نتیجه |
| **`result.level`** | `String` | سطح پیام خروجی |

### نمونه پاسخ استعلام عودت موفق (Response Example)

```json
{
  "providerId": "1592502763000",
  "trackingCode": "571000000098",
  "status": 0,
  "transferDate": "1592502763000",
  "destinationType": 1,
  "destination": "IR120120000000001234567890",
  "result": {
    "title": "SUCCESS",
    "status": 0,
    "message": "عملیات با موفقیت انجام شد",
    "level": "INFO"
  }
}
```
