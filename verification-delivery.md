# مستندات تایید نهایی پرداخت و تحویل کالا (Verification & Delivery)

این بخش به تشریح دو فرآیند حیاتی و نهایی پرداختی می‌پردازد:
1.  **تایید نهایی پرداخت (Verify):** برای تمام تراکنش‌ها اجباری است.
2.  **تحویل کالا/خدمات (Deliver):** منحصراً برای خریدهای اعتباری و اقساطی (Credit / BNPL) اجباری است.

---

## ۱. وب‌سرویس تایید نهایی پرداخت (Payment Verification)

پس از بازگشت کاربر از درگاه پرداخت و دریافت موفقیت‌آمیز نتیجه تراکنش در صفحه کال‌بک، پذیرنده **باید** وب‌سرویس تایید نهایی (Verify) را فراخوانی کند.

> [!CAUTION]
> چنانچه تراکنش در دیجی‌پی با موفقیت پرداخت شده باشد اما وب‌سرویس تایید نهایی (Verify) توسط پذیرنده فراخوانی نشود، تراکنش پس از چند دقیقه به طور خودکار لغو شده (Reverse) و وجه خریدار به حساب او بازگردانده می‌شود.

*   **آدرس متد (Endpoint):** `digipay/api/purchases/verify`
*   **متد ارسال (HTTP Method):** `POST`
*   **نوع فرمت بدنه (Body Format):** `application/json; charset=UTF-8`

### پارامترهای کوئیری (Query Parameters)

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`type`** | `int` | نوع تراکنش بر اساس جدول کدهای پرداخت (مانند `0` برای IPG یا `11` برای کیف پول یا `5` برای اعتبار) |

### هدرهای درخواست (Request Headers)

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx
Content-Type: application/json; charset=UTF-8
```

### فیلدهای بدنه درخواست (Request Body Fields)

| نام فیلد | نوع داده | اجباری | توضیحات |
| :--- | :---: | :---: | :--- |
| **`trackingCode`** | `String` | **بله** | کد پیگیری دیجی‌پی که در صفحه کال‌بک ارسال شده است |
| **`providerId`** | `String` | **بله** | شناسه خرید یکتا سمت سیستم پذیرنده |

### نمونه کد درخواست تایید پرداخت (cURL Example)

```bash
curl --location --request POST 'https://uat.mydigipay.info/digipay/api/purchases/verify?type=5' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx' \
--header 'Content-Type: application/json' \
--data-raw '{
    "trackingCode": "10357963991735727353649",
    "providerId": "9345622059488682121"
}'
```

---

## ۲. پاسخ وب‌سرویس تایید نهایی (Response Fields)

سیستم پس از اجرای تایید نهایی، جزییات کامل تراکنش را به همراه ساختار پاسخ زیر بازمی‌گرداند:

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`trackingCode`** | `String` | کد پیگیری تراکنش دیجی‌پی |
| **`providerId`** | `String` | شناسه تراکنش سمت پذیرنده |
| **`amount`** | `String` | مبلغ نهایی خرید به ریال |
| **`paymentGateway`** | `Enum` | نوع درگاه متصل شده: `0` (درگاه IPG)، `3` (کیف پول Wallet)، `4` (اعتبار CPG) |
| **`terminalId`** | `String` | شماره ترمینال بانکی پرداخت (مخصوص IPG) |
| **`rrn`** | `String` | شماره مرجع بانکی (مخصوص IPG) |
| **`maskedPan`** | `String` | شماره کارت ماسک شده خریدار (مخصوص IPG) |
| **`pspCode`** | `String` | کد PSP بانکی ارائه دهنده درگاه |
| **`pspName`** | `String` | نام انگلیسی PSP بانکی |
| **`fpCode`** | `String` | کد تأمین‌کننده اعتبار خریدار (در صورت پرداخت اعتباری) |
| **`fpName`** | `String` | نام تأمین‌کننده اعتبار خریدار (مثال: `DIGIPAY`) |
| **`additionalInfo`** | `Object` | جزییات تکمیلی تراکنش اعتباری (جدول ۲-۱) |
| **`result.status`** | `Integer` | کد وضعیت فرآیند تایید (`0` به معنای موفقیت است) |
| **`result.message`** | `String` | پیام متنی وضعیت تایید نهایی |
| **`result.level`** | `String` | سطح پیام وضعیت تایید (مانند `INFO`) |

### ۲-۱. فیلدهای شیء `additionalInfo` در پاسخ تایید پرداخت

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`prepaymentAmount`** | `long` | مبلغ پیش‌پرداخت به همراه کارمزد خدمات دیجی‌پی |
| **`cashAmount`** | `long` | مبلع پرداخت شده نقد از موجودی کیف پول یا کارت شتابی |
| **`creditAmount`** | `long` | مبلغ پرداخت شده از محل سهمیه اعتبار اعطا شده دیجی‌پی |
| **`instantFinalization`** | `Boolean` | آیا تراکنش اعتباری به صورت آنی قطعی شده است؟ |
| **`generateInvoice`** | `Boolean` | آیا فاکتور قانونی صادر شده است؟ |

### نمونه پاسخ تایید پرداخت موفق (Response Example)

```json
{
  "trackingCode": "19259313601650191846745",
  "providerId": "132713002000200010",
  "amount": "200000",
  "paymentGateway": 4,
  "additionalInfo": {
    "prepaymentAmount": 0,
    "cashAmount": 0,
    "creditAmount": 200000,
    "instantFinalization": false,
    "generateInvoice": false,
    "fpCode": "7",
    "fpName": "DIGIPAY"
  },
  "result": {
    "status": 0,
    "message": "عملیات با موفقیت انجام شد",
    "level": "INFO"
  }
}
```

---

## ۳. وب‌سرویس تحویل کالا (Purchase Delivery API)

این وب‌سرویس **منحصراً** برای خریدهایی که به روش **اعتباری یا اقساطی (Credit / BNPL)** انجام شده‌اند الزامی است. هدف از این وب‌سرویس، اعلام رسمی تحویل اقلام فیزیکی یا مجازی به مشتری است تا فرآیند قسط‌بندی یا تسویه اعتباری دیجی‌پی کلید بخورد.

> [!IMPORTANT]
> برای تراکنش‌های اعتباری و اقساطی، پس از Verify موفق، باید کالا را آماده نموده و حداکثر پس از تحویل نهایی به مشتری، این وب‌سرویس را فراخوانی کنید. عدم فراخوانی این وب‌سرویس در مهلت قانونی مقرر، ممکن است باعث جریمه یا مسدودی پرداخت اعتباری تراکنش شود.

*   **آدرس متد (Endpoint):** `digipay/api/purchases/deliver`
*   **متد ارسال (HTTP Method):** `POST`
*   **نوع فرمت بدنه (Body Format):** `application/json; charset=UTF-8`

### پارامترهای کوئیری (Query Parameters)

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`type`** | `int` | نوع تراکنش اعتباری (معمولاً `5` برای اعتبار اقساطی یا `13` برای BNPL) |

### هدرهای درخواست (Request Headers)

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx
Content-Type: application/json; charset=UTF-8
Agent: WEB
Digipay-Version: 2022-02-02
```

### فیلدهای بدنه درخواست تحویل کالا (Request Body Fields)

| نام فیلد | نوع داده | اجباری | توضیحات |
| :--- | :---: | :---: | :--- |
| **`deliveryDate`** | `Long` | **بله** | زمان تحویل کالا به صورت برچسب زمان یونیکسی به میلی‌ثانیه |
| **`invoiceNumber`** | `String` | **بله** | شماره فاکتور فیزیکی یا سیستمی تحویل باربری / رسید تحویل |
| **`trackingCode`** | `String` | **بله** | کد پیگیری دیجی‌پی تراکنش اصلی |
| **`products`** | `Array[String]` | **بله** | لیستی از کدهای محصولات تحویل داده شده در این مرسوله |

### نمونه کد درخواست اعلام تحویل کالا (cURL Example)

```bash
curl --location --request POST 'https://uat.mydigipay.info/digipay/api/purchases/deliver?type=5' \
--header 'Agent: WEB' \
--header 'Digipay-Version: 2022-02-02' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx' \
--data-raw '{
    "deliveryDate": 1592502763000,
    "invoiceNumber": "7471288365484",
    "trackingCode": "5239470511667728782510",
    "products": [
        "product-4",
        "product-5",
        "product-6",
        "product-7"
    ]
}'
```

### نمونه پاسخ اعلام تحویل کالا (Response Example)

```json
{
  "result": {
    "status": 0,
    "message": "عملیات با موفقیت انجام شد",
    "level": "INFO"
  }
}
```
</div>
