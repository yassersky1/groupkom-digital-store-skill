# Digital products (codes and digital cards)

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. Labels are «Arabic / English». Classes as in `settings-tree.md`.

## 1. The store-wide switch

- On `/{locale}/admin/settings`, card «المنتجات الرقمية»: «بيع المنتجات الرقمية (الأكواد والبطاقات الرقمية)», save «حفظ». Default on.
- Off: customers see no digital products anywhere, the sidebar loses «رقمي», the dashboard drops the codes card, a new offer cannot target a digital product. **Nothing is deleted**; past orders keep their codes («تم إيقاف المنتجات الرقمية. لم يُحذف شيء.»).
- While off, every `/admin/digital/...` page shows «المنتجات الرقمية متوقفة» with the link «فتح مفتاح المنتجات الرقمية».
- Turning it on or off is M, only when the merchant names it. This one switch is the platform's design; there is no second digital setting to look for.

## 2. Structure

A **digital product** (for example a game or a gift brand) holds **cards** (a denomination with a price). Each card holds **codes** (the stock). Customers buy a card; on payment the order gets codes.

Screens (tabs «التجارة الرقمية», «المنتجات الرقمية», «البطاقات», «مخزون الأكواد»):

| Route | Screen |
|---|---|
| `/{locale}/admin/digital` | hub; link «طلبات رقمية» to `/admin/orders?source=digital` |
| `/{locale}/admin/digital/products`, `/new`, `/{id}` | digital products |
| `/{locale}/admin/digital/cards`, `/new`, `/{id}` | cards |
| `/{locale}/admin/digital/codes`, `/{categoryId}` | code stock |

## 3. Digital product form (M)

| Label | Required | Rules |
|---|---|---|
| الاسم (عربي), الاسم (إنجليزي) | yes | translation helper as for products |
| الوصف (عربي), الوصف (إنجليزي) | no | |
| الترتيب | no | default 0 |
| صورة | no | 1:1, 1200 × 1200 recommended; PNG, JPEG, WebP |
| نشط | default on | |

List: search, «إخفاء» / «نشر» (acts at once), edit, **DANGER** «حذف» (panel «تأكيد الحذف؟ لا يمكن التراجع.», English buttons "Confirm" / "Cancel"; R), «ترتيب العرض» / «حفظ الترتيب» (only without a search).

## 4. Card form (M)

Needs a digital product first («أنشئ منتجاً رقمياً أولاً.»).

| Label | Required | Rules |
|---|---|---|
| المنتج | yes | the digital product |
| الاسم (عربي), الاسم (إنجليزي) | yes | |
| الوصف (عربي/إنجليزي) | no | |
| السعر | yes | 0 or more, two decimals, default 0: **an unknown price is never saved** (same rule as products) |
| صورة | no | as above |
| تسليم أكواد فوري / Instant code delivery | default on | |
| نشط | default on | |

The card page shows «متاح: {stock}» and a link to its codes. List: search, product filter, columns product, name, price, available, active; «إخفاء» / «نشر», edit, codes, **DANGER** delete (R; it does not check for codes first).

## 5. Codes — the sensitive part

Codes are money. Treat every code like a password.

- **Add codes (R)**: «استيراد أكواد» on `/admin/digital/codes`: choose the product and the card, paste «الأكواد (سطر لكل كود)», save. Duplicates are skipped («كل الأكواد مكررة.»), blank lines dropped, no file upload, no stated maximum. Success «تمت إضافة الأكواد.». Paste only codes the merchant gave for that card, never keep a copy, never put codes in the report (give counts only).
- The summary table shows counts only: «متاح», «محجوز», «مُسلَّم», total.
- **The card's code page shows every available and delivered code in clear.** Open it only when the task needs it, and never copy codes out.
- **«استخدام أكواد / Use codes» (R, DANGER)**: marks the N oldest available codes as delivered with no order and shows them on screen and in the page address («الأكواد المستخدمة»). It consumes stock and cannot be undone. Only on the merchant's explicit order with the card and the number.
- Delete one available code (R): «حذف هذا الكود المتاح؟». Delivered codes cannot be deleted.

## 6. Orders of digital cards

Codes are delivered when an order becomes «مدفوع» or «تم التسليم» (`orders-and-customers.md` §3): the customer gets them by e-mail, and by WhatsApp when codes were delivered. Not enough codes → the status change is refused.

## 7. What the agent reports

Products and cards created or changed (names, prices), code counts added per card (never the codes), and anything it could not check. Options and add-ons do not apply to digital products.
