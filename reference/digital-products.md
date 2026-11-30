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

Codes are money. They are **digital inventory codes** (SKILL.md rule 4): the merchant enters and reveals them; the agent never pastes, types, copies or reads them out, and reports counts only.

- **Add codes (O for the agent; the merchant does it)**: «استيراد أكواد» on `/admin/digital/codes`: the merchant chooses the product and the card, fills «الأكواد (سطر لكل كود)» himself and saves. Duplicates are skipped («كل الأكواد مكررة.»), blank lines dropped, no file upload, no stated maximum. Success «تمت إضافة الأكواد.». If the merchant sends codes in a message, do not enter them: ask him to enter them himself, and afterwards read back the counts only.
- The summary table shows counts only: «متاح», «محجوز», «مُسلَّم», total.
- **The card's code page shows every available and delivered code in clear.** The agent does not open it to read codes; counts are in the summary table. If a task needs that page, the merchant opens it.
- **«استخدام أكواد / Use codes» (O for the agent, DANGER)**: marks the N oldest available codes as delivered with no order. It consumes stock and cannot be undone. The merchant does it himself: the page that follows shows the codes in clear, and digital inventory codes are the merchant's alone (SKILL.md rule 4). [since NEXT-RELEASE] The page then opens on the «مُسلَّمة» / Delivered tab with the codes just taken marked «أُخذ الآن» under the line «هذه الأكواد التي أخذتها الآن (n)، وهي معلَّمة في الجدول أدناه.»; the codes are not in the page address and stay listed in that tab. Before NEXT-RELEASE the panel shows them under «الأكواد المستخدمة» and also puts them in the page address (browser history, server logs), cutting a long list: on such a store tell the merchant to update the store before using the button, and to treat codes taken that way as seen by anyone with access to those logs or that browser.
- Delete one available code: «حذف هذا الكود المتاح؟» on the card's code page, so the merchant does it (the page shows the codes). Delivered codes cannot be deleted.

## 6. Orders of digital cards

Codes are delivered when an order becomes «مدفوع» or «تم التسليم» (`orders-and-customers.md` §3): the customer gets them by e-mail, and by WhatsApp when codes were delivered. Not enough codes → the status change is refused.

## 7. What the agent reports

Products and cards created or changed (names, prices), code counts per card as the summary shows them (never the codes), and anything it could not check. Options and add-ons do not apply to digital products.
