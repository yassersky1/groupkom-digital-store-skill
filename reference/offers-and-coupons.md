# Offers and coupons

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. Labels are «Arabic / English». Classes as in `settings-tree.md`.

Screen: `/{locale}/admin/discounts`, title «الخصومات / Discounts», sidebar group «المبيعات». One page, two parts: «كوبونات الخصم / Coupons» and «العروض / Offers». Not limited to Pro.

Class: creating or editing an offer or a coupon is **M** when the merchant names it with its values; deleting is **R** (DANGER, cannot be undone).

## 1. What works today (say it plainly)

- **Offers work.** An active offer lowers the price on product cards, product pages, the home section «العروض والخصومات», the page `/{locale}/offers` («جميع العروض») and in the cart.
- **A percentage offer applies in every country. A fixed-amount offer applies only in the main country** (the amount is in the main currency; other markets ignore it).
- **Coupons do nothing yet.** They can be created, edited and deleted, but no storefront, cart or checkout screen accepts a coupon code, and «مرات الاستخدام» never rises. **Never tell the merchant or a customer that a coupon will give a discount.** If the merchant asks for a coupon, create it only if they still want it after you say this, and write it in the report.
- The payments switch «كوبونات الخصم» changes nothing for customers (nothing reads it).
- An offer's «الحد الأدنى للطلب» is stored but not applied by the storefront.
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
| الحد الأدنى للطلب | no | stored, not applied (§1) |
| يبدأ في / Starts at, ينتهي في / Ends at | no | date and time; empty = no limit |
| إظهار الشارة / Show badge | default on | the badge shows only when the price really changes |
| نص الشارة (عربي) / (إنجليزي) | no | empty = «عرض خاص» / "Special Offer" |
| نشط / Active | default on | |

There is no section or brand target: for a whole section, make one offer per category, or ask the merchant.

Which offer wins: when several offers match a product, the first in the store's internal order wins (there is no order control in the panel). Avoid overlapping offers; if one exists, report it.

List columns: ID, name, «ينطبق على», value (with %), active, «تعديل العرض», «حذف».

## 3. Coupon form (see §1: not redeemed)

| Label | Required | Rules |
|---|---|---|
| رمز الكوبون / Coupon code | yes | stored in capitals; unique («رمز الكوبون مستخدم مسبقاً.») |
| الاسم (عربي) / (إنجليزي) | no | |
| النوع | yes | «نسبة مئوية» or «مبلغ ثابت» |
| القيمة | yes | 0 or more |
| الحد الأدنى للطلب, أقصى خصم | no | 0 or more |
| أقصى استخدامات | no | whole number, 1 or more |
| ينتهي في | no | date and time |
| نشط | default on | |

List: ID, code, name, value, «مرات الاستخدام», active, «تعديل الكوبون», «حذف».

The merchant assistant can also propose a coupon (it is created only after the merchant presses «تأكيد التغيير»); the same rule applies.

## 4. Delete (R, DANGER)

«حذف» → panel «تأكيد الحذف؟ لا يمكن التراجع.» with English buttons "Confirm" / "Cancel". Permanent. To stop an offer without losing it, untick «نشط» or set «ينتهي في».

Notices: «تم حفظ الكوبون.», «تم حذف الكوبون.», «تم حفظ العرض.», «تم حذف العرض.». Errors: «اختر المنتج أو التصنيف الذي ينطبق عليه العرض.», «المنتج أو التصنيف المختار غير موجود في هذا المتجر.».

## 5. Procedure for an offer

1. Ask: what (all, a category, or a product), percentage or amount, value, dates, badge text. For a multi-country store, say that a fixed amount works only in the main country and suggest a percentage if the offer must show everywhere.
2. Check existing offers for an overlap on the same target.
3. Fill the form, read «السعر بعد الخصم», save, read the notice.
4. Check a product of the target on the storefront: the new price, the badge, `/{locale}/offers`, and each market.
5. Report the offer, its window, where it shows and any market where it does not apply.

The `super` design can also show an offer box on product pages (`design.md` §5).
