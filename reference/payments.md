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
| المحافظ / Wallets | `enable_wallets` | a stored switch only: no checkout method, balance or customer screen uses it (checked in code); it does not add a way to pay. [since NEXT-RELEASE] hidden from this list (its stored value is kept); the way to pay by wallet is «التحويل إلى محفظة» (§3c) |
| PayPal | `enable_paypal` | legacy switch |

- [since 3.3.0] «كوبونات الخصم» lets signed-in customers apply a coupon in the cart and at checkout (`offers-and-coupons.md` §1). Off by default, also on existing stores after the update. R like every switch here. Every payment method then charges the discounted total.
- Before 3.3.0: «كوبونات الخصم» has **no effect** (coupons are not redeemed).

Other markets have their own payment flags on the countries page (`markets.md` §3) and, [since NEXT-RELEASE], in §3b below.

Notice: «تم حفظ خيارات الدفع.»

## 2. Bank account — save «حفظ البنك / Save bank»

«اسم البنك / Bank name», «رقم الآيبان / IBAN», «هاتف البنك / Bank phone». Shown to customers who pay by transfer, in the main country, and in every other country that has no bank account of its own (§3b). R: type only the values the merchant gives, and read them back to the merchant before saving.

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

## 3b. [since NEXT-RELEASE] Other payment methods by country («طرق الدفع الأخرى حسب الدولة / Other payment methods by country»)

Shown when the store has at least one market besides the main country, under the gateways. One box per non-main market (country name, currency code, «غير معروضة للعملاء الآن» when the market is not offered). The main country is not listed: it uses §1 and §2.

| Label | Effect |
|---|---|
| التحويل البنكي / Bank transfer | customers of that country can pay by transfer and upload the receipt (same receipt review as the main country) |
| الدفع عند الاستلام / Cash on delivery | customers of that country can pay on delivery |
| الحساب البنكي لهذه الدولة / Bank account for this country: «اسم البنك» (160), «رقم الآيبان» (80), «هاتف البنك» (60) | what customers of that country see for the transfer; the amount is in that country's currency |

- Save «حفظ طرق الدفع / Save payment methods» → «تم حفظ طرق الدفع للدولة.». Every change is R; type only the bank values the merchant gives and read them back before saving.
- Both switches are off for a market until the merchant turns them on. The store checks the country of every order: a method that is off in that country is refused at checkout, whatever the app or website sends.
- Bank transfer needs that country's «اسم البنك» and «رقم الآيبان»: «التحويل البنكي في هذه الدولة يحتاج اسم البنك ورقم الآيبان الخاص بها.» (`country_bank_details_required`). Emptying the account while bank transfer stays on is refused the same way: turn bank transfer off first. A country that already had bank transfer on without its own account can still save its other switch unchanged.
- Notice «التحويل البنكي يعمل في هذه الدولة ويعرض حساب المتجر الرئيسي…»: bank transfer was turned on earlier without an account of the country; customers there see the main store account. Tell the merchant and ask for the country's account.
- Before the database update the account fields are hidden («حساب بنكي خاص بكل دولة يحتاج تحديث قاعدة البيانات…») and only the two switches save.
- Changing another country needs the Pro plan («تعديل دول البيع الأخرى يحتاج الباقة الاحترافية.»).
- [since NEXT-RELEASE] Each market's box also has its own «محفظة هذه الدولة / Wallet for this country» (§3c), saved with the same button. Before 3c's release there is no wallet method: «المحافظ» in §1 is not a way to pay.

## 3c. [since NEXT-RELEASE] Wallet transfer («التحويل إلى محفظة / Wallet transfer»)

A manual way to pay, like bank transfer: the customer sends the amount to the store's wallet outside the store (a phone wallet or any other kind), uploads the transfer receipt, and the order waits as «قيد المراجعة» (`pending_approval`) until staff approve it (same receipt review as bank transfer, `orders-and-customers.md`). Customers see the wallet name, number and holder only on the checkout page.

- **Store wallet** (main country, or a store that sells in one country): its own box «التحويل إلى محفظة» on `/admin/payments`, always shown. Save «حفظ المحفظة / Save wallet» → «تم حفظ محفظة المتجر.». Every change is R.
- **Other markets:** «محفظة هذه الدولة» inside each market's box (§3b), saved with «حفظ طرق الدفع»; Pro plan like the rest of §3b. A market never shows the store wallet.

| Label | Limit | Note |
|---|---|---|
| التحويل إلى محفظة / Wallet transfer (switch) | — | off for every store and market until the merchant turns it on |
| اسم المحفظة / Wallet name | 80 | the wallet's brand or name, required to turn it on |
| رقم المحفظة أو الهاتف / Wallet or phone number | 60 | letters, digits, `+ - . _ @ /` and spaces; required to turn it on |
| اسم صاحب المحفظة (اختياري) / Wallet holder name (optional) | 120 | |

- Turning it on without name and number is refused: «التحويل إلى محفظة يحتاج اسم المحفظة ورقمها.» (`wallet_details_required`), in a market «التحويل إلى محفظة في هذه الدولة يحتاج اسم المحفظة ورقمها.» (`country_wallet_details_required`). Emptying them while it is on is refused the same way: turn it off first.
- Another character in a field: «قيمة غير صالحة في الحساب البنكي أو المحفظة.» (`invalid_field`). Type only the values the merchant gives and read them back before saving.
- Before the database update the boxes say «التحويل إلى محفظة يحتاج تحديث قاعدة البيانات أولاً. حتى ذلك لا يظهر للعملاء.» and nothing about the wallet saves; everything else on the page works.
- The new store website shows it only where it already accepts bank-transfer receipts; the store's mobile app shows it only after an app update. The old PHP website checkout does not offer it.
- Wallet orders show the method «تحويل إلى محفظة / Wallet transfer» on invoices; in order lists the method may show as `wallet`.

## 4. Legacy forms

Shown only while per-country gateways are not available on the store's database: Sadad, Stripe, PayPal and MyFatoorah forms with secret fields (placeholders «مُعيَّن — اتركه فارغاً للإبقاء» / «فارغ = إبقاء القيمة الحالية»). Secrets: never typed by the agent. PayPal display fields («اسم العلامة», «رابط العودة», «رابط الإلغاء») are M.

## 5. What an agent must not do

- Never type, paste, read aloud or copy a key, secret, merchant id or webhook secret.
- Never activate, stop or delete a gateway, or change a payment switch, unless the merchant names that exact action.
- Never test a gateway by placing a real order.
- After any change, tell the merchant which payment methods customers now see in each country, and that it was not tested with a real payment.
