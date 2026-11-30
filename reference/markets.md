# Selling in several countries (markets)

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. Labels are «Arabic / English». Classes as in `settings-tree.md`. This file gathers in one place what other files say per screen.

## 1. Words

- **Store country** («دول المتجر»): a country the store accepts. A plain store country («دولة مسموحة») buys in the store currency from the main catalogue.
- **Market** («سوق»): a store country with its own currency, prices, stock and payment methods. Badges: «سوق», «الدولة الرئيسية», «غير مفعلة», «غير معروضة».
- **Main country** («الدولة الرئيسية»): the first market. It keeps the store's base prices and stock and the store's payment settings.
- The platform **never converts** money: each market's price is the number typed for it (`rules.md` §3).

## 2. Plans

- **Standard (and any plan without Pro): one country.** The country list accepts one country («باقتك تتضمن دولة واحدة بعملة المتجر. الدول الإضافية والأسواق بعملاتها وأسعارها تحتاج باقة Pro.»).
- **Pro, or a trial: several countries and markets.** Making a non-main market, or reordering, needs Pro («جعل دولة سوقًا مستقلًا يحتاج باقة Pro.»).
- If the plan drops below Pro, markets are kept but not shown to visitors («بيانات هذا السوق محفوظة لكنه لا يُعرض للزوار في باقتك الحالية…»).
- An installation not managed by the licence server has no plan limit.

## 3. Where each part is set

| What | Screen | Class |
|---|---|---|
| store countries list | `/admin/settings/countries`, «دول المتجر» | M (removing a country: R; a market must be stopped first) |
| market currency code (3 letters, ISO 4217) and «اسم العملة الظاهر» (60) | same page, «الأسواق: عملة وأسعار لكل دولة» | M |
| make the main country | «اجعلها الدولة الرئيسية» (no confirmation; locked while other markets exist; its currency cannot change then) | R |
| make a market | «اجعلها سوقًا» | M on order |
| market «مفعلة» | same | M |
| payment methods per market: «تحويل بنكي», «الدفع عند الاستلام», «بوابة الدفع», «الاستلام من الفرع» | same, «طرق الدفع في هذه الدولة» | R (changes checkout) |
| stop a market | «إيقاف السوق» + tick box | R, forbidden without explicit order (`settings-tree.md` §19) |
| product price and stock per market | product edit, «الأسعار والكميات حسب الدولة» (`ui-tree.md` §5) | M |
| version price per market | product form, version rows (`fields.md` §6) | M |
| delivery cities, areas and fees per country | `/admin/delivery`, «دولة التوصيل» tabs (`delivery.md`) | M |
| payment gateway per country | `/admin/payments`, «بوابات الدفع حسب الدولة» (`payments.md`) | R |
| contacts per country | social page and contact-us editor, «وسائل خاصة بهذه الدولة» (`pages-and-contacts.md` §3) | M on order |
| stock view per country | `/admin/inventory`, «المخزون في دولة» (read only) | — |

Main-country payment methods are the store's own switches on the payments page («الدولة الرئيسية تستخدم إعدادات الدفع الحالية للمتجر.»). A market's «بوابة الدفع» works only if the store-wide online payment switch is on, the market flag is on, and an active gateway in that country supports its currency («تُعرض بوابة الدفع فقط إذا كانت تدعم عملة هذه الدولة.»). Bank details are the store's for every country.

## 4. Missing prices

- Products list: «أسعار ناقصة في دول أخرى (N)» filters to products with a missing market price; each shows «سعر ناقص: {countries}». «عرض كل المنتجات» clears it; «كل المنتجات مسعّرة في كل الدول.» when none.
- Product page: notice «غير معروض في كل الدول» with lines «{row} بدون سعر في {country} ولن يظهر هناك.» (up to 8, then «و{count} أخرى.»).
- Version rows: «لا سعر في {country}: هذا الصف لن يظهر هناك.»
- A missing price is a valid state ("not sold there"). Fill it only with a price the merchant gave or the rate rule in `rules.md` §3.

## 5. What the visitor sees

- The country is the one chosen in the header switch, else the visitor's location when it is a served country, else the main country.
- Served = the main country plus active markets with a currency, only while the plan allows several.
- Prices, stock, delivery list, payment methods and per-country contacts follow that country. Percentage offers apply everywhere; fixed-amount offers only in the main country (`offers-and-coupons.md`).
- The old PHP checkout sells in the main country only. (Not verified which checkout a given store uses; check with the merchant before promising checkout in another market.)

## 6. Checks before a multi-country task

1. Read «دول المتجر» and the markets (read only).
2. Note the main country, its currency, each market and currency, and which are «غير معروضة».
3. Never stop a market, change the main country or remove a country unless the merchant orders that exact action.
