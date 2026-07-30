<div align="center">

<img src="images/bluelogo.png" alt="Safra Logo" width="160"/>

# سفرة | Safra

### منصة حجز تذاكر الحافلات بين مدن فلسطين

[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![RTL](https://img.shields.io/badge/UI-Arabic_RTL-0A4F67?style=for-the-badge)](#)

**رحلتك تبدأ من هنا** — حجز سريع، مقاعد واضحة، وتذاكر إلكترونية.

[المميزات](#-المميزات) · [التقنيات](#-التقنيات) · [التثبيت](#-التثبيت-والتشغيل) · [قاعدة البيانات](#-قاعدة-البيانات) · [واجهة البرمجة](#-واجهة-البرمجة-api)

</div>

---

## نظرة عامة

**سفرة (Safra)** منصة ويب لحجز تذاكر السفر البري بين المدن الفلسطينية (رام الله، نابلس، القدس، الخليل وغيرها).

تمكّن المسافر من التسجيل، اختيار المسار والتاريخ والوقت، حجز المقاعد عبر خريطة مقاعد تفاعلية، ثم إدارة تذاكره الإلكترونية — كل ذلك بواجهة عربية كاملة باتجاه RTL.

| العنصر | التفاصيل |
|--------|----------|
| **اسم المنتج** | سفرة — Safra Travel Platform |
| **النوع** | نظام حجز تذاكر حافلات |
| **الجمهور** | مسافرو النقل البري داخل فلسطين |
| **اللغة** | العربية (RTL) |
| **السنة** | 2025 |

---

## المميزات

### للمسافر
- **صفحة رئيسية** تعريفية بوجهات سريعة (رام الله، نابلس، القدس، الخليل)
- **تسجيل وإنشاء حساب** مع تشفير كلمات المرور (`password_hash`)
- **بحث الرحلات** حسب نقطة الانطلاق، الوجهة، والتاريخ
- **اختيار الوقت** مع إظهار السعة والمقاعد المحجوزة
- **خريطة مقاعد** تفاعلية (32 مقعدًا — 8 صفوف × 4 أعمدة A–D)
- **تذاكر إلكترونية** برمز QR فريد لكل تذكرة (`ABML-#####`)
- **إدارة التذاكر**: عرض، تغيير المقعد، أو إلغاء الحجز

### تجربة المستخدم
- واجهة عربية كاملة مع خط **Cairo** و**Bootstrap 5 RTL**
- تقويم عربي عبر **Flatpickr**
- تدفق حجز سلس من الصفحة الرئيسية حتى تأكيد الحجز
- جلسات آمنة عبر PHP Sessions

---

## التقنيات

| الطبقة | التقنية |
|--------|---------|
| **الخادم** | PHP (mysqli + Prepared Statements) |
| **قاعدة البيانات** | MySQL / MariaDB |
| **الواجهة** | HTML5 · CSS3 · Vanilla JavaScript |
| **مكتبات UI** | Bootstrap 5.3.2 RTL · Bootstrap Icons 1.11.3 |
| **الخطوط** | Google Fonts — Cairo |
| **التقويم** | Flatpickr (اللغة العربية) |
| **الخادم المحلي** | Laragon (Apache + PHP + MySQL) |
| **المصادقة** | PHP Sessions · `password_hash` / `password_verify` |

> المشروع مبني بأسلوب **PHP صفحات كلاسيكية** (بدون Laravel / Composer / npm) — خفيف وسريع التشغيل على Laragon.

---

## هيكل المشروع

```text
bus3/
├── images/                  # شعارات وصور الواجهة
│   ├── bluelogo.png
│   ├── whitelogo.png
│   ├── bus.jpg
│   └── neon.png
│
├── homepage.html            # الصفحة الرئيسية
├── form.php                 # واجهة تسجيل الدخول / إنشاء حساب
├── login.php                # معالجة تسجيل الدخول
├── signup.php               # معالجة إنشاء الحساب
├── me.php                   # جلب بيانات المستخدم الحالي (JSON)
│
├── booking.php              # صفحة البحث وحجز الرحلة
├── trips.php                # واجهة الرحلات (مسارات / أوقات / مقاعد)
├── seats.html               # خريطة اختيار المقاعد
├── booking-success.html     # صفحة تأكيد الحجز
│
├── ticket.html              # تذاكري
├── ticket_create.php        # إنشاء تذكرة
├── tickets_list.php         # قائمة تذاكر المستخدم
├── ticket_update.php        # تعديل المقعد
├── ticket_delete.php        # إلغاء التذكرة
│
├── db.php                   # اتصال قاعدة البيانات
└── README.md
```

---

## تدفق الاستخدام

```text
الصفحة الرئيسية
      │
      ▼
تسجيل الدخول / إنشاء حساب  ──►  form.php
      │
      ▼
اختيار المسار والتاريخ والوقت  ──►  booking.php + trips.php
      │
      ▼
اختيار المقاعد  ──►  seats.html
      │
      ▼
إنشاء التذكرة  ──►  ticket_create.php
      │
      ▼
تأكيد الحجز  ──►  booking-success.html
      │
      ▼
تذاكري (عرض / تعديل / إلغاء)  ──►  ticket.html
```

---

## التثبيت والتشغيل

### المتطلبات
- [Laragon](https://laragon.org/) (أو Apache + PHP 8+ + MySQL)
- تفعيل امتداد **mysqli** في PHP
- متصفح حديث

### الخطوات

**1. وضع المشروع**

```text
C:\laragon\www\bus3
```

**2. إنشاء قاعدة البيانات**

```sql
CREATE DATABASE safra
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

**3. إنشاء الجداول** (انظر قسم [قاعدة البيانات](#-قاعدة-البيانات) أدناه)

**4. ضبط الاتصال** في ملف `db.php`:

```php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "safra";
```

**5. تشغيل Laragon** ثم فتح:

```text
http://bus3.test/homepage.html
```

أو:

```text
http://localhost/bus3/homepage.html
```

**6. إنشاء حساب** من `form.php` ثم ابدأ الحجز.

---

## قاعدة البيانات

قاعدة البيانات: **`safra`**

### مخطط الجداول

#### `user`
| العمود | النوع | الوصف |
|--------|-------|--------|
| `user_id` | INT PK AI | معرّف المستخدم |
| `username` | VARCHAR | البريد الإلكتروني (للدخول) |
| `password` | VARCHAR | كلمة المرور المشفّرة |
| `phone_number` | VARCHAR | رقم الهاتف |

#### `passenger`
| العمود | النوع | الوصف |
|--------|-------|--------|
| `passenger_id` | INT PK | يساوي `user.user_id` |
| `email` | VARCHAR UNIQUE | البريد |
| `first_name` | VARCHAR | الاسم الأول |
| `last_name` | VARCHAR | اسم العائلة |

#### `trip`
| العمود | النوع | الوصف |
|--------|-------|--------|
| `trip_id` | INT PK AI | معرّف الرحلة |
| `bus_id` | INT | الحافلة المرتبطة |
| `start_location` | VARCHAR | نقطة الانطلاق |
| `end_location` | VARCHAR | الوجهة |
| `start_time` | TIME / VARCHAR | وقت المغادرة |
| `price` | DECIMAL | سعر التذكرة |

#### `ticket`
| العمود | النوع | الوصف |
|--------|-------|--------|
| `ticket_id` | INT PK AI | معرّف التذكرة |
| `qr_code` | VARCHAR | رمز فريد مثل `ABML-12345` |
| `date` | DATE | تاريخ السفر |
| `booking_time` | VARCHAR | وقت الرحلة |
| `status` | VARCHAR | مثل `booked` |
| `seat_id` | VARCHAR | المقعد مثل `1A` أو `3C` |
| `passenger_id` | INT FK | المسافر |
| `trip_id` | INT FK | الرحلة |

### مثال SQL لإنشاء الجداول

```sql
CREATE TABLE `user` (
  `user_id` INT AUTO_INCREMENT PRIMARY KEY,
  `username` VARCHAR(191) NOT NULL,
  `password` VARCHAR(255) NOT NULL,
  `phone_number` VARCHAR(30) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `passenger` (
  `passenger_id` INT PRIMARY KEY,
  `email` VARCHAR(191) NOT NULL UNIQUE,
  `first_name` VARCHAR(100) NOT NULL,
  `last_name` VARCHAR(100) NOT NULL,
  CONSTRAINT `fk_passenger_user`
    FOREIGN KEY (`passenger_id`) REFERENCES `user`(`user_id`)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `trip` (
  `trip_id` INT AUTO_INCREMENT PRIMARY KEY,
  `bus_id` INT DEFAULT NULL,
  `start_location` VARCHAR(100) NOT NULL,
  `end_location` VARCHAR(100) NOT NULL,
  `start_time` VARCHAR(20) NOT NULL,
  `price` DECIMAL(10,2) NOT NULL DEFAULT 10.00
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE `ticket` (
  `ticket_id` INT AUTO_INCREMENT PRIMARY KEY,
  `qr_code` VARCHAR(50) NOT NULL,
  `date` DATE NOT NULL,
  `booking_time` VARCHAR(20) NOT NULL,
  `status` VARCHAR(30) NOT NULL DEFAULT 'booked',
  `seat_id` VARCHAR(10) NOT NULL,
  `passenger_id` INT NOT NULL,
  `trip_id` INT NOT NULL,
  CONSTRAINT `fk_ticket_passenger`
    FOREIGN KEY (`passenger_id`) REFERENCES `passenger`(`passenger_id`),
  CONSTRAINT `fk_ticket_trip`
    FOREIGN KEY (`trip_id`) REFERENCES `trip`(`trip_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### بيانات تجريبية للرحلات

```sql
INSERT INTO `trip` (`bus_id`, `start_location`, `end_location`, `start_time`, `price`) VALUES
(1, 'رام الله', 'نابلس', '08:00', 10.00),
(1, 'رام الله', 'القدس', '09:30', 10.00),
(1, 'نابلس', 'الخليل', '11:00', 10.00),
(1, 'القدس', 'رام الله', '14:00', 10.00),
(1, 'الخليل', 'نابلس', '16:30', 10.00);
```

---

## واجهة البرمجة (API)

لا يوجد راوتر منفصل — كل ملف PHP هو نقطة نهاية مستقلة.

### الصفحات

| المسار | الوصف |
|--------|--------|
| `homepage.html` | الصفحة الرئيسية |
| `form.php` | تسجيل الدخول / إنشاء حساب |
| `booking.php` | حجز رحلة |
| `seats.html` | اختيار المقاعد |
| `booking-success.html` | تأكيد الحجز |
| `ticket.html` | تذاكري |

### المصادقة والمستخدم

| المسار | الطريقة | الوصف |
|--------|---------|--------|
| `login.php` | `POST` | تسجيل الدخول ← إعادة توجيه إلى `booking.php` |
| `signup.php` | `POST` | إنشاء حساب ← إعادة توجيه إلى `form.php` |
| `me.php` | `GET` | إرجاع `{ "display_name": "..." }` |

### الرحلات — `trips.php`

| الوضع | المعاملات | النتيجة |
|-------|-----------|---------|
| `?mode=routes` | — | المسارات المتاحة |
| `?mode=locations` | — | كل المواقع |
| `?mode=times` | `from`, `to`, `date` | الأوقات والسعة |
| `?mode=reserved` | `trip_id`, `date`, `time` | المقاعد المحجوزة |

### التذاكر (تتطلب جلسة مسجّلة)

| المسار | الطريقة | الجسم / النتيجة |
|--------|---------|------------------|
| `ticket_create.php` | `POST` JSON | `{ trip_id, date, booking_time, seats[] }` |
| `tickets_list.php` | `GET` | `{ tickets: [...] }` |
| `ticket_update.php` | `POST` JSON | `{ ticket_id, seat }` |
| `ticket_delete.php` | `POST` JSON | `{ ticket_id }` |

> عند عدم تسجيل الدخول تُرجع الواجهات المحمية حالة **401** مع `not_logged_in`.

---

## المصادقة والأمان

- كلمة المرور تُخزَّن بـ **`password_hash()`** وتُتحقق بـ **`password_verify()`**
- الجلسة تحفظ `user_id` و `username`
- عند التسجيل يُنشأ سجل في `user` وسجل مقابل في `passenger` بنفس المعرّف
- عمليات التعديل والحذف مقيدة بملكية التذكرة (`passenger_id` = المستخدم الحالي)
- الاستعلامات تستخدم **Prepared Statements** لتقليل مخاطر SQL Injection

---

## لقطات الشاشة

> أضف صورًا حقيقية للمشروع داخل مجلد `docs/screenshots/` ثم حدّث الروابط أدناه.

| الشاشة | الملف المقترح |
|--------|----------------|
| الصفحة الرئيسية | `docs/screenshots/home.png` |
| تسجيل الدخول | `docs/screenshots/auth.png` |
| حجز الرحلة | `docs/screenshots/booking.png` |
| خريطة المقاعد | `docs/screenshots/seats.png` |
| تذاكري | `docs/screenshots/tickets.png` |

---

## خارطة الطريق

- [ ] لوحة تحكم للمسؤول (إدارة الرحلات والحافلات)
- [ ] بوابة دفع إلكترونية
- [ ] توليد QR حقيقي ديناميكيًا
- [ ] إشعارات البريد / WhatsApp بعد الحجز
- [ ] نقل إعدادات قاعدة البيانات إلى ملف `.env`
- [ ] صفحات: من نحن، المساعدة، الخصوصية
- [ ] تسجيل الخروج عبر endpoint مخصص

---

## المساهمة

المشروع تعليمي / تطبيقي. للمساهمة:

1. انسخ المستودع (Fork / Clone)
2. أنشئ فرعًا للميزة: `git checkout -b feature/my-feature`
3. ارفع التعديلات وافتح Pull Request

---

## الترخيص

© 2025 **Safra Travel Platform**. جميع الحقوق محفوظة.

---

<div align="center">

**سفرة** — تنقّل بسهولة بين مدن فلسطين

`PHP` · `MySQL` · `Bootstrap RTL` · `JavaScript`

</div>
