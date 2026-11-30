# Offers and coupons

Checked for skill 2.1.0 against the platform source of release NEXT-RELEASE, in code, not in a signed-in session. Parts marked with a release exist only from that release on (`SKILL.md` §6). Labels are «Arabic / English». Classes as in `settings-tree.md`.

Screen: `/{locale}/admin/discounts`, title «الخصومات / Discounts», sidebar group «المبيعات». One page, two parts: «كوبونات الخصم / Coupons» and «العروض / Offers». Not limited to Pro.

Class: creating or editing an offer is **M** when the merchant names it with its values. Creating or editing a coupon is **R** (explicit order naming the code and its values): from NEXT-RELEASE a coupon can take money off real orders. Deleting either is **R** (DANGER, cannot be undone).

## 1. What works today (say it plainly)

- **Offers work.** An active offer lowers the price on product cards, product pages, the home section «العروض والخصومات», the page `/{locale}/offers` («جميع العروض») and in the cart.
- [since NEXT-RELEASE] **Countries (stores serving two or more countries, §2b).** An offer runs in «كل الدول» (default, and every older offer) or only in the countries chosen in it; **an offer limited to chosen countries does not exist anywhere else** (no price cut, no badge). A **percentage** offer has one percentage everywhere it runs. A **fixed-amount** offer runs in a country only where that country's amount is typed, in that country's currency, never converted; with no amount it does not run there (older fixed offers therefore run in the main country only until amounts are typed). A single-country store has no country controls.
- Before NEXT-RELEASE: **a percentage offer applies in every country; a fixed-amount offer applies only in the main country** (the amount is in the main currency; other markets ignore it). There is no country choice in the form.
- [since NEXT-RELEASE] **Coupons work at checkout while the payments switch «كوبونات الخصم» / "Discount coupons" is on** (`/admin/payments`). It is off by default, also on existing stores after the update; switching it is R (`payments.md`). While it is off, customers cannot apply a code («المتجر لا يقبل كوبونات الخصم حالياً.»). The rules:
  - the customer must be signed in to apply a code (guests see «لديك كوبون خصم؟ سجّل الدخول لتطبيقه على طلبك.»); one coupon per order (a new code replaces the current one; coupons never stack);
  - it discounts the store products only, after product offers (options and add-ons included), never the delivery fee, never digital products, never below zero;
  - minimum order, maximum discount, expiry and maximum uses are enforced, and the coupon's countries (§3b);
  - a use is counted when the order is placed; it is given back when an order that was never paid is cancelled, set to failed or deleted; an order that was ever paid keeps its use (`orders-and-customers.md` §3).
- Before NEXT-RELEASE: **coupons do nothing.** They can be created, edited and deleted, but no storefront, cart or checkout screen accepts a coupon code, and «مرات الاستخدام» never rises; the payments switch «كوبونات الخصم» changes nothing for customers. **Never tell the merchant or a customer that a coupon will give a discount** there (nor on a newer store while the switch is off). If the merchant asks for a coupon, create it only if they still want it after you say this, and write it in the report.
- An offer's «الحد الأدنى للطلب» (and, from NEXT-RELEASE, the per-country minimums) is stored but not applied by the storefront.
- An offer on a digital product («منتج رقمي») is stored but not applied on the storefront.

## 2. Offer form

Opened empty («عرض جديد») or with `?offer_id=N` («تعديل العرض»). Save: «حفظ». While editing: «إلغاء التعديل».

| Label | Required | Rules |
|---|---|---|
| الاسم (عربي) / الاسم (إنجليزي) | no | the offer's name in the list |
| النوع / Type | yes | «نسبة مئوية» (percentage, default) or «مبلغ ثابت» (fixed amount) |
| القيمة / Value | yes | 0 or more, two decimals. **No 100 % cap** for a percentage: check the number before saving |
| ينطبق على / Applies to | yes | «الكل» (every product), «فئة المتجر» (one category), «منتج المتجر» (one product), «منتج رقمي» (only while digital products are on) |
| target search | when a category or product is chosen | type in «ابحث بالاسم…», pick from «اختر من القائمة»; «المحدد:» shows the pick. One target per offer. Error «اختر عنصرًا من القائمة.» |
| السعر بعد الخصم | — | a helper that shows the result; for a fixed offer «أو اكتب السعر النهائي» computes the amount from a final price |
| الحد الأدنى للطلب | no | stored, not applied (§1). From NEXT-RELEASE, in a multi-country store it is typed per country (§2b) |
| يبدأ في / Starts at, ينتهي في / Ends at | no | date and time; empty = no limit |
| إظهار الشارة / Show badge | default on | the badge shows only when the price really changes |
| نص الشارة (عربي) / (إنجليزي) | no | empty = «عرض خاص» / "Special Offer" |
| نشط / Active | default on | |

There is no section or brand target: for a whole section, make one offer per category, or ask the merchant.

### 2b. [since NEXT-RELEASE] Countries of an offer (shown only while the store serves two or more countries)

Fieldset «الدول التي يعمل فيها العرض» / "Countries this offer runs in" (not shown for a digital-product offer, which stays for all countries):

| Control | Rules |
|---|---|
| «كل الدول» / "All countries" (default) or «دول محددة فقط» / "Only chosen countries" | radio. Chosen: tick boxes under «اختر الدول» / "Choose the countries" (country, currency code, main marked «الرئيسية»); at least one («اختر دولة واحدة على الأقل.») |
| hint | percentage: «النسبة نفسها في كل الدول التي يعمل فيها العرض.»; fixed: «اكتب مبلغ الخصم لكل دولة بعملتها. لا يتم تحويل المبالغ بين العملات.» |
| value field of a fixed offer | becomes «مبلغ الخصم في {country} ({currency})» / "Discount in {country} ({currency})" for the main country; hidden (saved as 0) when the main country is not chosen |
| «مبلغ الخصم في {country} ({currency})» | fixed offers, one per other country of the offer; above 0, two decimals. Empty: «بدون مبلغ لن يعمل العرض في {country}.» |
| «الحد الأدنى للطلب في {country} ({currency})» / "Minimum order in {country} ({currency})" | one per country of the offer, replacing the single minimum field; optional; stored, not applied (§1) |

The badge text stays one per offer. Errors: «اختر دولة واحدة على الأقل، أو اختر «كل الدول».», «مبلغ غير صحيح: اكتب رقمًا أكبر من صفر بخانتين عشريتين على الأكثر، والحد الأدنى صفر أو أكثر.», «إحدى الدول المختارة لم تعد ضمن دول متجرك. أعد تحميل الصفحة.», «تغيّرت دول متجرك منذ فتح هذه الصفحة. أعد تحميل الصفحة، ثم احفظ العرض مرة أخرى. لم يُحفظ شيء.», «اختيار الدول للعروض يحتاج تحديث قاعدة البيانات أولاً. لم يُحفظ شيء.», «متجرك يبيع الآن في دولة واحدة، لذلك لا توجد دول للاختيار. أعد تحميل الصفحة.», «تعذر قراءة اختيار الدول. أعد تحميل الصفحة وحاول مرة أخرى.».

Which offer wins: when several offers match a product, the first in the store's internal order wins (there is no order control in the panel). Avoid overlapping offers; if one exists, report it.

List columns: ID, name, «ينطبق على», value (with %), active, «تعديل العرض», «حذف».

[since NEXT-RELEASE] In a multi-country store the list adds «الدول» / "Countries" («كل الدول», the countries where it runs, or «لا يعمل في أي دولة الآن.»), the fixed amounts per country in the value column, and for a fixed offer a warning per country without an amount: «لا يوجد مبلغ في {country}: العرض لا يعمل هناك.» / "No amount for {country}: the offer does not run there." Older fixed offers show it for every non-main country: that is how they always worked, now visible; type amounts only on the merchant's order.

## 3. Coupon form (see §1: redeemed only from NEXT-RELEASE, with the switch on)

| Label | Required | Rules |
|---|---|---|
| رمز الكوبون / Coupon code | yes | stored in capitals; unique («رمز الكوبون مستخدم مسبقاً.») |
| الاسم (عربي) / (إنجليزي) | no | |
| النوع | yes | «نسبة مئوية» or «مبلغ ثابت» |
| القيمة | yes | 0 or more |
| الحد الأدنى للطلب, أقصى خصم | no | 0 or more |
| أقصى استخدامات | no | whole number, 1 or more |
| ينتهي في | no | date and time |
| [since NEXT-RELEASE] عدد مرات الاستخدام للعميل الواحد / Uses per customer | no | whole number, 1 or more; empty = no per-customer limit («اتركه فارغاً بلا حد للعميل.») |
| [since NEXT-RELEASE] تاريخ البدء / Start date | no | date and time; empty = works from now; must be before the expiry |
| نشط | default on | |

List: ID, code, name, value, «مرات الاستخدام», active, «تعديل الكوبون», «حذف».

- [since NEXT-RELEASE] A percentage coupon is above 0 and at most 100 («نسبة الكوبون يجب أن تكون أكبر من صفر ولا تتجاوز 100.»). «مرات الاستخدام» shows `used / max`. A note on the page says either «يكتب العميل الكوبون في السلة أو صفحة الدفع بعد تسجيل الدخول. كوبون واحد لكل طلب، ويُخصم من سعر المنتجات فقط (لا من التوصيل ولا من المنتجات الرقمية).» or, while the switch is off, «الكوبونات لا تُقبل الآن في صفحة الدفع: فعّل «كوبونات التخفيض» في إعدادات الدفع ليتمكن العملاء من استخدامها.» with the link «إعدادات الدفع». The switch it names is labelled «كوبونات الخصم» on the payments page.

- [since NEXT-RELEASE] **Uses per customer and start date.** A customer who reached the per-customer number reads «استخدمت هذا الكوبون العدد الأقصى من المرات المسموح بها لك.»; a use that is given back (an unpaid order cancelled) frees it again. **Before its start date a coupon looks like a wrong code to customers** («رمز الكوبون غير صحيح أو غير متاح.»): say so when the merchant asks why a new code "does not work". The list shows «للعميل: N» and «يبدأ في …». Dates are the platform's clock (Riyadh time), as for offers. Errors: «عدد مرات الاستخدام للعميل الواحد يجب أن يكون رقماً صحيحاً من 1 فأكثر، أو اتركه فارغاً.», «تاريخ البدء يجب أن يكون قبل تاريخ الانتهاء.», «حدّ العميل وتاريخ البدء يحتاجان تحديث قاعدة البيانات أولاً. لم يُحفظ شيء.» (stop and tell the merchant; it is not something an agent can fix).

### 3b. [since NEXT-RELEASE] Countries of a coupon (shown only while the store serves two or more countries)

Fieldset «الدول التي يعمل فيها الكوبون» / "Countries this coupon works in": «كل الدول» (default, and every older coupon) or «دول محددة فقط», tick boxes under «اختر الدول». A coupon chosen for some countries does not work elsewhere («هذا الكوبون لا يعمل في الدولة المختارة.» at checkout).

- Percentage: one percentage everywhere («النسبة نفسها في كل الدول. أقصى خصم والحد الأدنى للطلب يُكتبان لكل دولة بعملتها.»); per other country «أقصى خصم في {country} ({currency})» / "Maximum discount in {country} ({currency})" (empty = no cap there).
- Fixed: «مبلغ الخصم في {country} ({currency})» per other country; empty: «بدون مبلغ لن يعمل الكوبون في {country}.».
- Every country of the coupon: «الحد الأدنى للطلب في {country} ({currency})» (empty = no minimum there). The main country uses the usual value, minimum and maximum fields. Amounts are never converted.
- The list adds «الدول» («كل الدول», the countries, or «لا يعمل في أي دولة الآن.»), the amounts per country and the warning «لا يوجد مبلغ في {country}: الكوبون لا يعمل هناك.».
- Errors: «اختر دولة واحدة على الأقل، أو اختر «كل الدول».», «مبلغ غير صحيح: اكتب رقمًا أكبر من صفر بخانتين عشريتين على الأكثر (المبلغ وأقصى خصم)، والحد الأدنى صفر أو أكثر.», «تغيّرت دول متجرك منذ فتح هذه الصفحة. أعد تحميل الصفحة، ثم احفظ الكوبون مرة أخرى. لم يُحفظ شيء.», «إحدى الدول المختارة لم تعد ضمن دول متجرك. أعد تحميل الصفحة.», «اختيار الدول للكوبونات يحتاج تحديث قاعدة البيانات أولاً. لم يُحفظ شيء.».

What a customer reads when a code is refused (for the merchant's questions): «رمز الكوبون غير صحيح أو غير متاح.», «انتهت صلاحية هذا الكوبون.», «تم استخدام هذا الكوبون بالكامل.», «هذا الكوبون لا يعمل في الدولة المختارة.», «هذا الكوبون لا ينطبق على المنتجات الموجودة في سلتك.», «لم يصل طلبك إلى الحد الأدنى لهذا الكوبون.», «المتجر لا يقبل كوبونات الخصم حالياً.». Never test a coupon by placing an order.

The merchant assistant can also propose a coupon (it is created only after the merchant presses «تأكيد التغيير»); the same rule applies.

## 4. Delete (R, DANGER)

«حذف» → panel «تأكيد الحذف؟ لا يمكن التراجع.» with English buttons "Confirm" / "Cancel". Permanent. To stop an offer without losing it, untick «نشط» or set «ينتهي في».

Notices: «تم حفظ الكوبون.», «تم حذف الكوبون.», «تم حفظ العرض.», «تم حذف العرض.». Errors: «اختر المنتج أو التصنيف الذي ينطبق عليه العرض.», «المنتج أو التصنيف المختار غير موجود في هذا المتجر.».

## 5. Procedure for an offer

1. Ask: what (all, a category, or a product), percentage or amount, value, dates, badge text. For a multi-country store: [since NEXT-RELEASE] also ask all countries or which ones, and for a fixed amount the amount in each country's currency (never convert one yourself; a country left without an amount gets no offer); before NEXT-RELEASE, say that a fixed amount works only in the main country and suggest a percentage if the offer must show everywhere.
2. Check existing offers for an overlap on the same target.
3. Fill the form, read «السعر بعد الخصم», save, read the notice.
4. Check a product of the target on the storefront: the new price, the badge, `/{locale}/offers`, and each market.
5. Report the offer, its window, its countries, the amount per country, and any market where it does not apply (read the «الدول» column).

The `super` design can also show an offer box on product pages (`design.md` §5).
