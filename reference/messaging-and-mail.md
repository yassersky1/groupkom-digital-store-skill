# Messaging, e-mail and live chat

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. Labels are «Arabic / English». Classes as in `settings-tree.md`.

**The short rule.** Everything on these screens either reaches people outside the panel (customers, app users, any phone or address) or holds a secret. Sending anything is **R**: only when the merchant gives the exact text, the recipient, and the order to send, in that message. Keys and passwords are typed by the merchant, never by the agent.

## 1. Messaging centre — `/{locale}/admin/broadcasts`

Title «مركز الرسائل / Messaging Center» (sidebar «التشغيل»). Sections by `?section=`: «واتساب / Radkom» (default), «رسائل SMS», «البث والإشعارات», «السجل والمحاولات», «لايف شات» (link).

### 1a. App broadcast (R, outward, no confirmation)

Card «برودكاست التطبيق»: «العنوان (عربي)», «العنوان (إنجليزي)», «الرسالة (عربي)», «الرسالة (إنجليزي)» (at least one title and one message: «العنوان والرسالة مطلوبان.»). Button «إرسال البرودكاست» sends at once:

- a push notification to **every** installed copy of the store's app (Arabic text when present, else English);
- an inbox message to **every** customer of the store.

No audience choice, no preview, no undo. Success «تم قبول البرودكاست.». History «سجل البرودكاست» (read only).

### 1b. WhatsApp (RadKom)

- «ربط واتساب» with a state («غير مربوط», «لم يُختبر بعد», «مربوط», «يحتاج انتباهك», «الحالة غير معروفة»).
- «رمز وصول RadKom» (password box, «حفظ الرمز»): **secret, typed by the merchant**; blank keeps the saved key.
- «رسالة اختبار»: phone and message, «إرسال رسالة الاختبار» (R, outward: a real WhatsApp message to any number). Only to the number the merchant names.
- «مستلمو الإشعارات»: «هاتف المدير», «هواتف الموظفين (سطر لكل رقم)», «حفظ أرقام الإشعارات» (M on order; 8 to 15 digits; a bad staff line is dropped silently: read the list back). These numbers get WhatsApp alerts for new orders, admin sign-ins and live-chat requests; they are not shown on the storefront.
  - New-order alert: one WhatsApp message to each saved number for every order placed with store or card items (any payment method; an online-payment order is announced when it is placed, with the status «بانتظار الدفع»). It holds the order number (for example S120), the customer, the total, the status and the products. `[since NEXT-RELEASE]` the message is in Arabic, then the same facts in English (the status in both languages), and ends with one «رابط الطلب / Order link», a link to the order in the control panel (the page still asks for an admin sign-in); very long product lists are shortened with «…». `[since NEXT-RELEASE]` The messages go out one at a time, 20 to 30 seconds apart (manager first, then each staff number), so with ten numbers the last one arrives some 4 to 6 minutes after the order; this is on purpose, not a fault. Leaving both fields empty stops these alerts. It is sent through the store's RadKom key («رمز وصول RadKom»), not the verification-code sender, and never delays or blocks the order; if the alerts do not arrive, check that the key is saved and the numbers are read back correctly, then tell the platform operator (sending runs on the server).
  - `[since NEXT-RELEASE]` Cancellation alert: when a customer cancels his own order, each saved number gets one message, Arabic then English: «ألغى العميل الطلب» / "The customer cancelled the order", the order number, the customer, the total, the status before the cancellation, a sentence on what is due (a paid order: the refund is by hand; a bank order: check the receipt first; an online order still waiting for payment: money arriving later is in the gateway account), the customer's reason when given, and the order link. Sent like the new-order alert (one per number, 20 to 30 seconds apart). Nothing is sent when the merchant cancels. An automatic cancellation of an unpaid online order (`orders-and-customers.md` §3) sends no message.

### 1c. Sender of verification codes

«هوية مرسل رموز التحقق»: «رقم واتساب متجرك» or «رقم Groupkom Digital الرسمي» (100 codes a month included, then the merchant's RadKom balance). The choice is the merchant's (M on order). «مفتاح OTP» is a secret (merchant). «حذف المفتاح» → «نعم، احذف المفتاح» (R). «أرسل رمز اختبار» (R, outward; up to 5 an hour, counts toward the monthly codes); «تحقق من الوصول» (read, up to 30 an hour).

### 1d. SMS

«غير متاحة بعد»: nothing to set.

### 1e. History

«إشعارات العملاء», «رسائل واتساب» (full numbers and texts), «محاولات الإرسال (بيانات وصفية فقط)». Read only; personal data: summarise, do not copy.

## 2. Customer sign-up settings

`/admin/settings/customer-sign-in`: see `settings-tree.md` §7 (its test sends a real WhatsApp).

## 3. E-mail — `/{locale}/admin/email`

Title «البريد الإلكتروني». Professional mailboxes on the store's domain, used to send invoices, password resets and verification codes. Shows the plan and «{used} من {limit} بريد». Steps: domain → records and verification → mailboxes.

- Domain (R): «الدومين», «تسجيل الدومين» / «تغيير الدومين», the DNS records table (type, name, value, «نسخ», «مطلوب» / «مستحسن»), «تحقق». The merchant adds the records at their domain provider; the agent may read the table to them.
- «إنشاء بريد جديد» (R): «اسم البريد» (up to 32: letters, digits, `.`, `_`, `-`), «كلمة المرور» (at least 12, letters and numbers; «لن تظهر مرة أخرى») → **the merchant types or generates and keeps the password**. Tick «استخدام هذا البريد لإرسال الفواتير…». More than one mailbox: «قم بالترقية إلى برو لإنشاء حتى 5 حسابات».
- Per mailbox: «تنزيل ملف iPhone / Mac», «تغيير كلمة المرور» (merchant), «تعيين كمُرسِل» (asks the mailbox password: merchant), **DANGER** delete «حذف «{address}»؟» («سيتم حذف البريد ورسائله نهائياً…»), «حذف نهائي» / «تراجع» (R). Deleting the sender stops all store mail until another sender is chosen.
- «إعدادات برامج البريد»: IMAP, SMTP and POP3 settings (read only; give them to the merchant on request).
- «إرسال رسالة اختبار» (R, outward): sends "Test" to the address typed. Only to the merchant's own address on order.
- There is no inbox in the panel; mail is read in a mail app.

## 4. Live chat — `/{locale}/admin/live-chat`

Needs the live chat feature (Pro). Staff accounts also work here.

- Switch «تفعيل المحادثة المباشرة» (M on order). Off: «المحادثة المباشرة متوقفة حالياً…»; old conversations stay readable.
- «المحادثات»: list, «يحتاج فريقك» when the assistant handed over, «زائر سابق · للقراءة فقط».
- **«مسح الكل / Purge all»: deletes every conversation at once, no confirmation. Forbidden without an explicit order** (SKILL.md rule 3).
- Per conversation:
  - «استلام / Claim», «تدخل الأدمن / Admin take over», «موافقة» / «رفض» (staff requests).
  - «رد / Reply» with an optional picture (JPG, PNG, WebP, HEIC, 5 MB): **R, outward**. An agent replies only with the text the merchant approved for that conversation, and never promises a coupon, a refund or a delivery date the merchant did not give.
  - «إغلاق» / «إعادة فتح» (M on order), «حظر» / «إلغاء الحظر» (R: blocking is touching a customer), «فك الحظر» in «حماية اللايف شات».
  - «ملخص المساعد» and «إعادة المحادثة إلى المساعد» (hand the chat back to the AI assistant; M on order).

The AI assistant that answers customers is set on `/admin/ai-settings` (`ai-and-reports.md` §2).

## 5. What the agent may do without sending anything

Read the state of the WhatsApp link, the history counts, the e-mail plan and records, the list of conversations and their summaries, and report them. Nothing else on these screens is free.
