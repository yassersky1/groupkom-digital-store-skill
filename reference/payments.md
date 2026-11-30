# Payments

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. Labels are «Arabic / English». Classes as in `settings-tree.md`.

Screen: `/{locale}/admin/payments`, title «المدفوعات / Payments», reached from the Settings hub («إعدادات الدفع»), not from the sidebar.

Everything here changes how customers pay. Every change is **R** (explicit order naming the method or gateway and the change). Credentials are always typed by the merchant.

Note on the page: «تفعيل إتمام الطلب في Next يبقى عبر متغيرات البيئة التشغيلية فقط — هذه الخيارات لا تتجاوز بوابات الدفع.» These switches cannot turn on checkout if the platform has not enabled it for the store.

## 1. Payment options — save «حفظ الخيارات / Save options»

| Label | Key | Effect |
|---|---|---|
| العملة / Currency | `currency_name` | the currency label shown in the main country |
| مزود البوابة / Gateway provider | — | only while per-country gateways are not available |
| تحويل بنكي / Bank transfer | `enable_bank_transfer` | main country |
| الدفع عند الاستلام / Cash on delivery | `enable_cash_on_delivery` | main country |
| الاستلام من المتجر / Store pickup | `enable_store_pickup` | main country |
| الدفع الإلكتروني (مفتاح عام لكل المتجر) / Online payment (store-wide switch) | `enable_payment_gateways` | master switch for every country's gateway |
| كوبونات الخصم / Discount coupons | `enable_discount_coupons` | coupons at checkout; by release below |
| المحافظ / Wallets | `enable_wallets` | not verified what it changes for customers |
| PayPal | `enable_paypal` | legacy switch |

- [since NEXT-RELEASE] «كوبونات الخصم» lets signed-in customers apply a coupon in the cart and at checkout (`offers-and-coupons.md` §1). Off by default, also on existing stores after the update. R like every switch here. Every payment method then charges the discounted total.
- Before NEXT-RELEASE: «كوبونات الخصم» has **no effect** (coupons are not redeemed).

Other markets have their own payment flags on the countries page (`markets.md` §3).

Notice: «تم حفظ خيارات الدفع.»

## 2. Bank account — save «حفظ البنك / Save bank»

«اسم البنك / Bank name», «رقم الآيبان / IBAN», «هاتف البنك / Bank phone». Shown to customers who pay by transfer, in every country. R: type only the values the merchant gives, and read them back to the merchant before saving.

## 3. Gateways by country («بوابات الدفع حسب الدولة»)

Many gateways can be saved per country; only one works at a time.

- Add: «الخطوة 1: اختر الدولة» → «الخطوة 2: اختر بوابة الدفع» (only providers that support the country's currency) → «الخطوة 3: بيانات البوابة», buttons «التالي», «رجوع», «إلغاء», «حفظ البوابة». The credential fields are password boxes: **the merchant types them**; a blank field keeps the stored value.
- Row badges: «تعمل», «متوقفة», «الإعداد الحالي», «الربط غير متاح بعد», «لا تدعم عملة هذه الدولة», «بيانات ناقصة», «الدولة غير مفعّلة حالياً».
- «تشغيل / Activate» (R, **no confirmation**): starts it and stops any other gateway in the same country («تم تشغيل البوابة، وأُوقفت أي بوابة أخرى في نفس الدولة.»). In a non-main market it also turns on that market's online payment.
- «إيقاف / Stop» (R, no confirmation): customers lose that way to pay at once.
- «تعديل / Edit».
- «حذف / Delete» (R, DANGER): step «حذف بوابة الدفع» with the required tick «نعم، احذف هذه البوابة وبياناتها.». Refused while orders wait for payment through it (`gateway_has_pending_payments`).
- A warning shows while the store-wide online payment switch is off.

Providers in the code (all four are wired in this source): سداد قطر / Sadad Qatar (QAR only), ماي فاتورة / MyFatoorah (KWD, SAR, AED, QAR, BHD, OMR, EGP, JOD), Stripe (many currencies), PayPal (25 currencies, none of them a Gulf or Arab currency, so it cannot be added in such a country: «هذه البوابة لا تدعم عملة الدولة المختارة.»). **Not verified:** which of these has been proven with real payments on a live store. Do not promise a gateway works until the merchant has tested a real payment.

Gateway errors worth knowing: «أكمل كل البيانات المطلوبة قبل التشغيل.» (`gateway_incomplete`), «لا يمكن تشغيل هذه البوابة بعد لأن ربطها بالمتجر غير متاح.» (`gateway_runtime_unavailable`), «توجد طلبات بانتظار الدفع عبر هذه البوابة. أوقفها بدلاً من حذفها، أو ألغِ تلك الطلبات أولاً.» (`gateway_has_pending_payments`), «يلزم تحديث قاعدة البيانات قبل استخدام البوابات حسب الدولة.».

## 4. Legacy forms

Shown only while per-country gateways are not available on the store's database: Sadad, Stripe, PayPal and MyFatoorah forms with secret fields (placeholders «مُعيَّن — اتركه فارغاً للإبقاء» / «فارغ = إبقاء القيمة الحالية»). Secrets: never typed by the agent. PayPal display fields («اسم العلامة», «رابط العودة», «رابط الإلغاء») are M.

## 5. What an agent must not do

- Never type, paste, read aloud or copy a key, secret, merchant id or webhook secret.
- Never activate, stop or delete a gateway, or change a payment switch, unless the merchant names that exact action.
- Never test a gateway by placing a real order.
- After any change, tell the merchant which payment methods customers now see in each country, and that it was not tested with a real payment.
