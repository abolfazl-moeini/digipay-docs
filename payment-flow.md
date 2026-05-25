# مستندات چرخه خرید و فرآیند پرداخت (Payment Flow & UPG)

این بخش به وب‌سرویس ایجاد تراکنش (تیکت خرید)، تعیین روش پرداخت و دریافت نتیجه پرداخت پس از بازگشت کاربر از درگاه می‌پردازد.

---

## ۱. ایجاد تیکت خرید (Create Purchase Ticket)

برای شروع فرآیند پرداخت، پذیرنده باید ابتدا یک تیکت خرید از دیجی‌پی درخواست کند. دیجی‌پی در پاسخ یک شناسه تیکت (`ticket`) و یک آدرس هدایت (`redirectUrl`) صادر خواهد کرد تا پذیرنده کاربر را به آن آدرس بفرستد.

*   **آدرس متد (Endpoint):** `digipay/api/tickets/business`
*   **متد ارسال (HTTP Method):** `POST`
*   **نوع فرمت بدنه (Body Format):** `application/json; charset=UTF-8`

### پارامترهای کوئیری (Query Parameters)

| نام فیلد | نوع داده | مقدار | توضیحات |
| :--- | :---: | :---: | :--- |
| **`type`** | `int` | `11` | برای درگاه یکپارچه UPG همواره مقدار عددی `11` ارسال می‌شود. |

### هدرهای درخواست (Request Headers)

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx
Content-Type: application/json; charset=UTF-8
Agent: WEB
Digipay-Version: 2022-02-02
```

---

## ۲. ساختار فیلدهای بدنه درخواست (Request Body Fields)

پذیرنده می‌تواند بر اساس نیاز خود فیلدهای زیر را در قالب JSON ارسال کند:

| نام فیلد | نوع داده | اجباری | توضیحات |
| :--- | :---: | :---: | :--- |
| **`amount`** | `Long` | **بله** | مبلغ خرید به واحد **ریال** |
| **`cellNumber`** | `String` | **بله** | شماره موبایل خریدار (مثال: `09123456789`) |
| **`providerId`** | `String` | **بله** | شناسه خرید یکتا سمت سیستم پذیرنده (مانند شماره فاکتور) |
| **`callbackUrl`** | `String` | **بله** | آدرسی از پذیرنده که خریدار پس از پرداخت به آن هدایت می‌شود (با متد `POST`) |
| **`basketDetailsDto`** | `Object` | خیر | اطلاعات سبد خرید (فقط برای روش‌های اعتباری و اقساطی **BPG** و **CPG** اجباری است) |
| **`splitDetailsList`** | `Array` | خیر | لیست مشخصات تسهیم تراکنش (حداکثر ۲ عضو) در صورت چندحسابی بودن |
| **`additionalInfo`** | `Map` | خیر | اطلاعات جانبی تراکنش (جهت انتخاب درگاه پیش‌فرض و میانبر درگاه) |

### ۲-۱. ساختار شیء `basketDetailsDto` (اطلاعات سبد خرید)
این فیلد برای خریدهای اعتباری و اقساطی الزامی است و هوش مصنوعی دیجی‌پی برای اعتبارسنجی کاربر به آن نیاز دارد:

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`basketId`** | `String` | شناسه یکتا به ازای هر سبد خرید |
| **`items`** | `Array[Object]` | لیستی از آیتم‌های موجود درون سبد خرید |

#### ساختار هر آیتم درون سبد خرید (`items`):

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`sellerId`** | `String` | شناسه فروشنده کالا |
| **`supplierId`** | `String` | شناسه تأمین‌کننده کالا |
| **`productCode`** | `String` | کد محصول |
| **`brand`** | `String` | برند کالا |
| **`productType`** | `Integer` | نوع کالا: `1` (بادوام)، `2` (مصرفی)، `3` (سرویس/خدمات)، `4` (مصرفی بادوام) |
| **`count`** | `Integer` | تعداد کالا |
| **`categoryId`** | `String` | دسته‌بندی کالا: `Mobile`، `laptop`، `tablet`، `gameconsole` |

---

### ۲-۲. ساختار فیلد تسهیم و بیمه (`splitDetailsList`)
تسهیم برای مواردی است که قرار است مبالغ تراکنش به حساب‌های شرکا و یا کارمزد بیمه و اشتراک پلاس واریز شود:

| نام فیلد | نوع داده | اجباری | توضیحات |
| :--- | :--- | :---: | :--- |
| **`type`** | `String` | **بله** | نوع تسهیم: `simple` (ساده/اشتراک پلاس)، `insurance` (بیمه کالا) |
| **`username`** | `String` | **بله** | نام کاربری دیجی‌پی مقصدی که تسهیم به آن انجام می‌شود |
| **`amount`** | `Long` | **بله** | مبلغ تسهیم به ریال |
| **`policies`** | `Array[Object]` | بستگی به نوع | لیست بیمه‌نامه‌ها (فقط در صورتی که `type` برابر با `insurance` باشد اجباری است) |
| **`policyHolder`** | `Object` | بستگی به نوع | اطلاعات خریدار بیمه (فقط در صورتی که `type` برابر با `insurance` باشد اجباری است) |

#### ساختار هر بیمه‌نامه (`policies`):

| نام فیلد | نوع داده | اجباری | توضیحات |
| :--- | :--- | :---: | :--- |
| **`id`** | `String` | خیر | شناسه بیمه محصول |
| **`variantId`** | `String` | **بله** | شناسه تنوع کالا |
| **`category`** | `String` | **بله** | دسته‌بندی کالا (بر اساس مقادیر مجاز دسته‌بندی) |
| **`brand`** | `String` | **بله** | برند محصول |
| **`model`** | `String` | **بله** | مدل محصول |
| **`serialNo`** | `String` | خیر | شماره سریال محصول |
| **`price`** | `Long` | **بله** | قیمت محصول |
| **`priceWithDiscount`** | `Long` | خیر | قیمت محصول با تخفیف (باید مساوی یا کمتر از قیمت اصلی باشد) |

#### ساختار اطلاعات خریدار بیمه (`policyHolder`):

| نام فیلد | نوع داده | اجباری | توضیحات |
| :--- | :--- | :---: | :--- |
| **`nationalCode`** | `String` | خیر | کد ملی خریدار |
| **`firstName`** | `String` | **بله** | نام خریدار |
| **`lastName`** | `String` | **بله** | نام خانوادگی خریدار |
| **`cellNumber`** | `String` | **بله** | شماره تلفن همراه خریدار |
| **`digiPlusCustomer`** | `Boolean` | خیر | وضعیت عضویت در دیجی‌پلاس (`true` / `false`) |
| **`postCode`** | `String` | خیر | کد پستی |
| **`address`** | `String` | **بله** | آدرس پستی دقیق |

---

### ۲-۳. میانبر درگاه و هدایت مستقیم (`additionalInfo`)
در صورتی که در وب‌سایت پذیرنده، کاربر روش پرداخت (مثلا مستقیم شتابی یا از کیف پول) را انتخاب کرده باشد، پذیرنده می‌تواند با پر کردن مقدار `preferredGateway` در شیء `additionalInfo` صفحه انتخاب ابزار دیجی‌پی را دور بزند و مستقیماً کاربر را به درگاه متناظر بفرستد.

#### مقادیر معتبر `preferredGateway`:
*   `0`: ابزار پرداخت کیف پول نقدی (Wallet)
*   `2`: ابزار پرداخت اینترنتی بانکی شتابی (IPG)

---

## ۳. پاسخ وب‌سرویس ایجاد تیکت (Response Fields)

سیستم پس از اعتبارسنجی فیلدها، ساختار پاسخ زیر را بازمی‌گرداند:

| نام فیلد | نوع داده | توضیحات |
| :--- | :---: | :--- |
| **`redirectUrl`** | `String` | آدرسی که باید کاربر را به آن هدایت کنید. |
| **`ticket`** | `String` | شناسه تیکت خرید دیجی‌پی. |
| **`result.status`** | `Integer` | کد وضعیت خروجی (`0` به معنی موفقیت است) |
| **`result.message`** | `String` | پیام متنی وضعیت تراکنش |
| **`result.level`** | `String` | سطح پیام وضعیت (مثلا `INFO`) |
| **`insurancePolicies`** | `Array[Object]` | در صورت وجود تراکنش بیمه، شناسه صادر شده به همراه شماره پیش‌نویس بیمه‌نامه |

---

## ۴. نمونه کدهای درخواست ایجاد تیکت (cURL Examples)

### نمونه ۱: خرید ساده از کیف پول یا درگاه مستقیم (IPG / Wallet) بدون جزییات سبد
```bash
curl --location --request POST 'https://uat.mydigipay.info/digipay/api/tickets/business?type=11' \
--header 'Agent: WEB' \
--header 'Digipay-Version: 2022-02-02' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx' \
--data-raw '{
    "cellNumber": "09303030875",
    "amount": 10000,
    "providerId": "32111",
    "callbackUrl": "http://example.com"
}'
```

### نمونه ۲: پرداخت به همراه تسهیم و بیمه‌نامه (Split details - Insurance)
```bash
curl --location --request POST 'https://uat.mydigipay.info/digipay/api/tickets/business?type=11' \
--header 'Agent: WEB' \
--header 'Digipay-Version: 2022-02-02' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx' \
--data-raw '{
    "cellNumber": "09190070450",
    "amount": 100000,
    "providerId": "-1106111147",
    "callbackUrl": "http://example.com",
    "splitDetailsList": [
        {
            "type": "simple",
            "amount": 21800,
            "username": "dk"
        },
        {
            "type": "insurance",
            "amount": 2180000,
            "policies": [
                {
                    "id": "1",
                    "brand": "DOX",
                    "model": "DOX",
                    "price": 100000000,
                    "category": "Mobile",
                    "serialNo": null,
                    "variantId": "37633302",
                    "priceWithDiscount": 100000000
                }
            ],
            "policyHolder": {
                "firstName": "first1038214",
                "lastName": "last1038214",
                "cellNumber": "09390054003",
                "nationalCode": "8085700281",
                "postCode": "1471656341",
                "address": "تهران، بلوار اباذر",
                "digiPlusCustomer": false
            }
        }
    ]
}'
```

### نمونه ۳: درخواست با دور زدن صفحه روش پرداخت و ورود مستقیم به درگاه بانکی (IPG)
```bash
curl --location --request POST 'https://uat.mydigipay.info/digipay/api/tickets/business?type=11' \
--header 'Agent: WEB' \
--header 'Digipay-Version: 2022-02-02' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.xxxx' \
--data-raw '{
    "cellNumber": "09335292905",
    "amount": 10000,
    "providerId": "811165310",
    "callbackUrl": "https://example.com",
    "additionalInfo": {
        "preferredGateway": 2
    }
}'
```

---

## ۵. پاسخ وب‌سرویس ایجاد تیکت (Response Example)

```json
{
  "redirectUrl": "https://uatweb.mydigipay.info/web-pay/tgs/v2:ab17ec383d654be3b009f9fc45202f80",
  "ticket": "v2:ab17ec383d654be3b009f9fc45202f80",
  "result": {
    "title": "SUCCESS",
    "status": 0,
    "message": "عملیات با موفقیت انجام شد",
    "level": "INFO"
  }
}
```

---

## ۶. فرآیند بازگشت کاربر و دریافت نتیجه پرداخت (Redirect Callback)

پس از اتمام عملیات پرداخت توسط کاربر در سامانه دیجی‌پی، کاربر مجدداً به آدرس تعیین شده در `callbackUrl` پذیرنده بازگردانده می‌شود. این بازگشت به صورت یک درخواست وب از متد **`POST`** به سرور پذیرنده ارسال خواهد شد.

### پارامترهای ارسالی به Callback پذیرنده (Callback Form Fields)

| نام فیلد | نوع داده | اجباری | توضیحات |
| :--- | :--- | :---: | :--- |
| **`amount`** | `Long` | **بله** | مبلغ تراکنش به ریال |
| **`providerId`** | `String` | **بله** | همان شناسه یکتا ارسالی پذیرنده در هنگام ایجاد تیکت |
| **`trackingCode`** | `String` | **بله** | کد پیگیری اختصاصی دیجی‌پی برای این تراکنش |
| **`result`** | `String` | **بله** | وضعیت کلی تراکنش پرداخت: `SUCCESS` یا `FAILURE` |
| **`type`** | `Integer` | **بله** | کد نوع درگاه استفاده شده جهت پرداخت (بخش ۶-۱) |
| **`rrn`** | `String` | خیر | شماره مرجع بانکی (Retrieval Reference Number) مخصوص درگاه IPG |
| **`psp`** | `Object` | خیر | اطلاعات درگاه پرداخت اینترنتی متصل شده در صورت استفاده از IPG |
| **`isCredit`** | `Boolean` | خیر | آیا پرداخت به صورت اعتباری/قسطی بوده است؟ (`true` / `false`) |

### ۶-۱. جدول کدهای نوع ابزار پرداخت (`type`)

| کد ابزار پرداخت (`type`) | نام انگلیسی | نام فارسی ابزار |
| :---: | :--- | :--- |
| **`0`** | IPG | درگاه پرداخت مستقیم شتابی |
| **`11`** | WALLET | کیف پول نقدی دیجی‌پی |
| **`5`** | CREDIT | خرید اقساطی سازمانی |
| **`13`** | BNPL | پرداخت اعتباری الان بخر بعداً پرداخت کن |
| **`24`** | CREDIT-CARD | کارت‌های اعتباری بانکی |

### ۶-۲. جدول کدهای درگاه پرداخت شتابی (`PSP Codes`)

در صورتی که پرداخت با IPG انجام شده باشد، کد درگاه در قالب فیلد PSP ارسال می‌گردد:

| کد PSP | نام PSP |
| :---: | :--- |
| **`001`** | SAMAN (بانک سامان) |
| **`002`** | PARSIAN (بانک پارسیان) |
| **`003`** | MELLAT (بانک ملت) |
| **`004`** | ENOVIN (پرداخت نوین آریا) |
| **`005`** | PASARGAD (بانک پاسارگاد) |
| **`006`** | FANAVA (فناوا کارت) |
| **`007`** | MELLI (بانک ملی) |
| **`008`** | IRKISH (کارت اعتباری ایران کیش) |

> [!CAUTION]
> دریافت نتیجه پرداخت در صفحه Callback صرفاً برای اطلاع‌رسانی اولیه به کاربر در مرورگر است. پذیرنده تحت هیچ شرایطی نباید تراکنش را بدون فراخوانی وب‌سرویس **تایید نهایی پرداخت (Verify)** که در مستند بعدی آمده است، تکمیل شده بداند!
