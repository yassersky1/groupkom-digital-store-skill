# Orders, invoices, customers and visitors

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. `{locale}` is `ar` or `en`. Labels are «Arabic / English». Classes: M, R, O as in `settings-tree.md`.

**The short rule.** Reading orders and customers is allowed when the task needs it. Every change on these screens is **R**: it needs the merchant's explicit order naming the order (or customer) and the action. A status change to «مدفوع» or «تم التسليم» and «إرسال فاتورة» send messages to the customer, cannot be taken back, and ask for no confirmation.

## 1. Orders list — `/{locale}/admin/orders`

- Title «الطلبات / Orders» (sidebar group «المبيعات»).
- [since NEXT-RELEASE] A red number next to «الطلبات» in the sidebar = orders waiting for action, store and digital, the same on every device (label «N طلبات بانتظار إجراء» / "N orders waiting for action"; at most «99+»): «بانتظار الموافقة», «مدفوع», and «بانتظار الدفع» unless the order is an unpaid online payment. Opening the list does not lower it; any status change out of those (for example «قيد المعالجة», «تم التسليم», «ملغي») does. Never change a status only to clear the number. New-order alerts: `operating-the-panel.md` §3.
- [since NEXT-RELEASE] Card **«استقبال الطلبات من الموقع / Take orders from the site»** above the filters: one switch and «حفظ / Save». ON (the default) = customers complete orders on the site and in the app. OFF = customers still see products and their cart, but completing an order shows «الطلب عبر الموقع غير متاح في هذا المتجر حالياً»; earlier orders are not touched. The line under the switch tells the state: on, off, «مقفل من إدارة المنصة» (the platform locked orders: the switch cannot turn them on; tell the merchant to contact the platform), «بانتظار تجهيز تقني» (a technical step is missing: contact support) or «يلزم تحديث قاعدة البيانات» (the switch is greyed out; orders are taken as usual). Changing the switch is **R**: it stops or restarts sales for every customer at once. Notices «تم تفعيل استقبال الطلبات.» / «تم إيقاف استقبال الطلبات.».
- Filters (one form): search «بحث» (order number, reference, customer name, e-mail, phone, first product name, payment method, status; no length limit); status «كل الحالات» or one status (§3); source «طلبات المتجر / Store orders» (default), «طلبات رقمية / Digital orders», «الكل / All»; «كل طرق الاستلام» / «توصيل / Delivery» / «استلام من المتجر / Store pickup» / «رقمي (بدون شحن)». Buttons «بحث», «إعادة تعيين».
- No date, country or payment filter; no sort control (newest first); no export; no bulk action.
- Columns: «رقم الطلب» (`#S{id}` store, `#D{id}` older digital orders), «العميل», «المنتج» (first item), «الدفع» (the raw method key), «الإجمالي» (amount · currency · country), «الحالة», «التاريخ», «الإجراءات».
- **The «الحالة» column is an editable select with an «تحديث / Update» button on every row.** It is the same action as on the order page (§3): never use it to "look".
- Row buttons: «عرض / View», «تنزيل فاتورة» (HTML file), «تنزيل PDF», **DANGER** «حذف الطلب».
- 50 per page, «صفحة N من M» with ← / →. Empty: «لا توجد نتائج.»

## 2. Order page — `/{locale}/admin/orders/{id}`

Title «تفاصيل الطلب #S{id}». Older digital orders open with `?source=digital`. «رجوع / Back».

Blocks:
1. «العميل / Customer»: name, e-mail, phone.
2. «الدفع / Payment»: method and provider, «الحالة», «حالة التوصيل» (`pending` or `delivered`, not translated).
3. «التوصيل / Delivery» (or «المنتج» for a digital order): city — area, address, building and unit; or «استلام من المتجر», «رقمي (بدون شحن)», «لا يوجد توصيل»; «رسوم التوصيل».
4. «الإجمالي / Total»: «المجموع الفرعي», «الخصم», delivery fee, total with currency and country, date, «ملاحظات» (the customer's checkout note, read-only, up to 500 characters).
   - [since 3.3.0] An order placed with a coupon shows «خصم الكوبون (CODE)» / "Coupon discount (CODE)" in place of «الخصم»; the invoice (HTML, PDF, e-mail) and the WhatsApp texts carry the same line.
5. «البنود / Items»: product with its version and chosen options, «الكمية», «سعر الوحدة», «المجموع».
6. «أكواد رقمية (عداد فقط)» for orders with digital cards: counts «محجوز» / «مُسلَّم», never the codes.

Action bar: status select + «تحديث الحالة», «إرسال فاتورة», «تنزيل فاتورة», «تنزيل PDF», «حذف الطلب». Older digital orders have only the status and delete.

Opening the page of an order that waits for an online payment asks the payment provider again and can change its status by itself. That is expected; report it if it happens.

Not in the panel: internal notes, a tracking number, editing the address or the items, a packing slip or delivery note, a refund button, a bank-transfer receipt viewer.

## 3. Statuses and what a change does

There is one status field; payment has no separate state.

| Key | Arabic | English |
|---|---|---|
| `pending_approval` | قيد المراجعة | Pending approval |
| `pending_payment` | بانتظار الدفع | Pending payment |
| `paid` | مدفوع | Paid |
| `processing` | قيد المعالجة | Processing |
| `delivered` | تم التسليم | Delivered |
| `failed` | فشل | Failed |
| `cancelled` | ملغي | Cancelled |

Any status can be set from any other; there is no order of steps and no confirmation.

| Change | Effect |
|---|---|
| to `paid` or `delivered` (from any other status) | **Sends the customer an e-mail with the invoice** (subject «… فاتورة الطلب وتسليم الأكواد #S{id}», the invoice attached) and, when digital codes are delivered, a **WhatsApp message with the codes**. Reserves and delivers the order's digital codes; if there are not enough codes nothing changes («لا يوجد عدد كافٍ من الأكواد المتاحة.»). `delivered` also sets «حالة التوصيل» to delivered. Messages and delivered codes cannot be taken back. |
| between `paid` and `delivered` | no new message |
| to `failed` or `cancelled` | Reserved digital codes go back to stock; delivered codes do not. «حالة التوصيل» goes back to pending. No message. Physical stock: [since NEXT-RELEASE] an order **placed on that release or later** gives its units back to the product (or to the exact variant row, in the market it was bought from), once; an order placed before it does not (it was taken when the order was placed). A «مكتمل» order never gives stock back, whatever it is set to afterwards; neither does a line whose product or variant row was deleted or rebuilt since (the variant rows are rebuilt when the product's variants are changed) |
| to `pending_approval`, `pending_payment` or `processing` | only the status changes ([since NEXT-RELEASE] unless the order was `failed` or `cancelled`: next row) |
| [since NEXT-RELEASE] from `failed` or `cancelled` back to any other status | The order takes its units again. If the stock no longer covers them the change is refused: «لا يكفي المخزون لإعادة فتح هذا الطلب. عدّل المخزون أولاً ثم أعد المحاولة.» / "There is not enough stock to open this order again. Adjust the stock first, then try again." Nothing changes then; tell the merchant, and do not adjust stock without his order |

Messages after a change: «تم تحديث الحالة.» or «تعذر تحديث الحالة.». A failed e-mail or WhatsApp does not undo the status.

[since NEXT-RELEASE] **The customer can cancel his own order** from the storefront («إلغاء الطلب» on his order page, then a confirmation page) or the app, without the merchant: while the order is «بانتظار الموافقة», «بانتظار الدفع» or «مدفوع», not yet delivered, (when paid) holds no card whose codes are delivered automatically, and has no payment under review. He cannot once the order is «قيد المعالجة»: setting «قيد المعالجة» is how the merchant says "I started this order". The effect is the same as the merchant's own «ملغي» (stock, coupon use, reserved codes). **Nothing is refunded by the panel**: a refund is always the merchant's, by hand, outside the panel.

- The order page then shows a notice for each cancellation the customer made: «ألغى العميل هذا الطلب بتاريخ … · الحالة قبل الإلغاء: …» (after the merchant reopens the order it reads «إلغاء سابق من العميل …» and stays), the customer's reason when he gave one, and what was due: «الطلب كان مدفوعًا: استرداد المبلغ يدوي ولا يتم تلقائيًا.», «أرفق العميل إيصال تحويل: تحقق منه قبل أي استرداد.», or, for an online order cancelled while it waited for its payment, «الطلب كان بانتظار دفع إلكتروني: إن وصل المبلغ لاحقًا فهو في حساب بوابة الدفع واسترداده يدوي.» (the customer may still have paid on a gateway page he had open: the merchant checks the gateway account).
- Report these notices to the merchant when you open such an order. Never promise the customer a refund, never mark anything refunded, and reopen a customer-cancelled order only on the merchant's order (a reopen takes the stock again, rule above).
- The merchant is alerted on WhatsApp (`messaging-and-mail.md` §1b). The customer gets no message.

[since NEXT-RELEASE] **An unpaid online order is cancelled by itself after 24 hours.** An order placed with online payment that is still «بانتظار الدفع» 24 hours after it was placed (25 hours after the customer last went to pay) becomes «ملغي» automatically, with the effect of the merchant's own «ملغي» (stock, coupon use, reserved codes). Nobody is messaged, neither the merchant nor the customer. It applies only to orders placed after the store got this release, never to cash or bank-transfer orders, and never to an order whose status the merchant changed himself (an order he reopens does not expire again).

- The order page shows «أُلغي الطلب تلقائيًا بتاريخ … لعدم إتمام الدفع خلال 24 ساعة.» (after a reopen: «إلغاء تلقائي سابق …») with the sentence about money that may still arrive in the gateway account.
- «سُجّلت لهذا الطلب دفعة تحتاج مراجعة (…): راجعها في حساب بوابة الدفع قبل أي إجراء.» on any order means a payment is recorded that the order's status does not show (for example the customer paid on a page he still had open after the automatic cancellation). Report it to the merchant at once and change nothing: no status change, no reopen, no promise of a refund. He checks the gateway account and decides. The notice appears only when the store itself recorded the payment: its absence does not prove that no money arrived, so for an automatically cancelled order the gateway account is always what the merchant checks.

[since 3.3.0] **Coupon uses.** A coupon's use is counted when the order is placed. It is given back when an order that was never paid is set to «ملغي» or «فشل», or deleted. An order that was ever paid («مدفوع», «قيد المعالجة», «تم التسليم», or paid online) keeps its use whatever happens later. Reopening a cancelled or failed order takes the use back, even when that passes the coupon's total or per-customer limit ([since NEXT-RELEASE] when the reopen itself goes through: it can be refused for lack of stock, §3, and then the use is not taken); the order page then shows «تنبيه: تجاوز الكوبون CODE حدّ استخدامه بإعادة فتح هذا الطلب. يبقى للطلب الخصم الذي مُنح له، ولا يستطيع أي عميل تجاوز الحد عند الدفع.» (report it to the merchant; nothing to fix). The e-mails and messages of a status change are the same as above.

**Bank transfer.** The panel does not show the customer's transfer receipt. Never set an order to «مدفوع» because a customer says they paid: the merchant checks the bank and gives the order.

## 4. Invoices

- «تنزيل فاتورة» downloads `INV-S{id}.html`; «تنزيل PDF» downloads `INV-S{id}.pdf`. Store orders only. The invoice language follows the panel language. The invoice keeps the store details of the day it was first issued.
- **«إرسال فاتورة» (R, outward)** e-mails the invoice to the order's customer: the summary, the invoice, and the delivered digital codes in plain text. It needs the store's e-mail set up. It can be sent again and again: send once, only on order. Messages: «تم إرسال الفاتورة.» / «تعذر إرسال الفاتورة حالياً.».
- [since NEXT-RELEASE] The invoice logo is the store logo «أيقونة المتجر»; without one the invoice shows the store name. An invoice first issued with a logo keeps that logo.
- Downloading an invoice is allowed (M) when the merchant asks for it; it contains the customer's data, so hand it only to the merchant.

## 5. Deleting an order (R, DANGER)

«حذف الطلب» → panel «هل أنت متأكد من حذف الطلب؟ لا يمكن التراجع.» with English buttons "Confirm" / "Cancel". It deletes the order for good and releases reserved codes; delivered codes stay used. Stock: [since NEXT-RELEASE] what the order still holds goes back, by the rules of §3 (an order placed on that release or later, not «مكتمل», not already cancelled or failed, whose stock went back then); before that release, and for older orders, stock is not returned. Only on an explicit order naming the order number. Suggest «ملغي» instead when the merchant only wants to cancel.

## 6. Customers — `/{locale}/admin/customers`

Reading: allowed when the task needs it (for example to answer "how many customers signed up this week"). Never copy customer data into a file, a note or another service; give it only to the merchant.

- List: title «العملاء», search (id, name, e-mail, phone), filter «الكل», «بريد موثق», «بريد غير موثق», «جوال موثق», «جوال غير موثق». Columns ID, «الاسم», «البريد», «الجوال», «حالة البريد», «حالة الجوال», «تاريخ التسجيل», «الإجراءات». 50 per page.
- Customer page `/{locale}/admin/customers/{id}`: «تفاصيل العميل #id», name and date, e-mail and phone with their verification state and code expiry. No orders, addresses or notes are shown here (search the orders list by the customer's e-mail or phone).

Actions (both **forbidden without an explicit order** naming the customer and the action):
- «كلمة مرور جديدة» + «تغيير»: sets a password (at least 6 characters), signs the customer out everywhere, sends them nothing, no confirmation. The agent never invents a password for a customer: the merchant types it.
- «حذف العميل» (DANGER): «تأكيد حذف العميل وكل بياناته؟ لا يمكن التراجع.»; deletes the customer account (their orders stay).

[since NEXT-RELEASE] **A customer can delete his own account** from the website («حذف الحساب» on his account page, with his password) as he already could from the app. He then appears in this list as «Deleted User» with an address ending `@deleted.local` and a phone starting `+000`: that is a deleted account, not an error. His personal data is erased (profile, addresses, favourites, cart, notifications); his orders stay in «الطلبات» with the name, e-mail and phone they were placed with, and open orders are still to be fulfilled. Nobody can sign in to a deleted account again, so do not use «كلمة مرور جديدة» on it, and do not use «حذف العميل» on it unless the merchant orders that. The deletion cannot be undone from the panel; a customer who wants to come back registers again.

Not in the panel: editing, blocking or messaging a customer from this screen. Blocking exists only for live-chat visitors (`messaging-and-mail.md` §4).

## 7. Online now — `/{locale}/admin/online`

Read only. «المتواجدون الآن»: visitors of the last 15 minutes, «إجمالي», «أعضاء», «زوار», and per row type, name, e-mail, phone, IP, current page, last seen. Refreshes itself every 30 seconds. Needs the analytics feature («هذه الميزة غير متاحة لهذه الخطة.» otherwise). Personal data: summarise counts, do not copy rows.

- [since 3.3.0] The page records visitors on installed stores. On releases before 3.3.0 the «المتواجدون الآن» page may stay empty on an installed store even with visitors: report it, it is not a store setting.
- [since 3.3.0] «الصفحة الحالية» shows the page path only (nothing after `?`). The list holds visitors seen in the last two hours on the server and at most 10,000 of them; on a very busy store or during a flood a new visitor may not be listed until older rows leave. Nothing to fix; report it if the merchant asks why a visitor is missing.

## 8. Error texts

`validation` «تعذر تنفيذ العملية.», `not_found` «العنصر غير موجود.», `insufficient_digital_codes` «لا يوجد عدد كافٍ من الأكواد المتاحة.», `send_failed` «تعذر إرسال الفاتورة حالياً.», `update_failed` «تعذر تحديث الحالة.», `password_too_short` «كلمة المرور يجب أن تكون 6 أحرف على الأقل.», `unauthorized` «انتهت الجلسة.», `csrf` «طلب غير صالح.». [since NEXT-RELEASE] `orders_switch_schema_required` «يلزم تحديث قاعدة البيانات قبل استخدام هذا المفتاح. تواصل مع الدعم الفني.».

## 9. Typical tasks

- "What orders are waiting?": filter status «قيد المراجعة» and «بانتظار الدفع», list them (number, customer name, total, date). Change nothing.
- "Mark order S123 as delivered": confirm with the merchant that the customer will get the invoice e-mail (and codes on WhatsApp if any), then set «تم التسليم» on that order only, read the notice, report.
- "Cancel order S123": set «ملغي». Tell the merchant that no money is refunded by the panel, and that stock comes back by itself only for an order placed since the release that added it (`[since NEXT-RELEASE]`, §3); for an older order he corrects the stock himself.
- "Resend the invoice": only on order; press «إرسال فاتورة» once.
- [since NEXT-RELEASE] "Stop taking orders for now" / "Open orders again": only on the merchant's explicit order. On «الطلبات» turn «استقبال الطلبات من الموقع» off (or on), press «حفظ», read the notice and the state line, report. If the line says «مقفل من إدارة المنصة», do not try again: report that the platform locked orders.
