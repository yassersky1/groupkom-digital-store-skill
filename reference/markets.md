# Selling in several countries (markets)

Checked for skill 2.1.0 against the platform source of release 3.3.0, in code, not in a signed-in session. Parts marked with a release exist only from that release on (`SKILL.md` §6). Labels are «Arabic / English». Classes as in `settings-tree.md`. This file gathers in one place what other files say per screen.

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
| [since NEXT-RELEASE] bank transfer, cash on delivery and the bank account of a non-main market | `/admin/payments`, «طرق الدفع الأخرى حسب الدولة» (`payments.md` §3b) | R |
| [since NEXT-RELEASE] wallet transfer of a non-main market | same box, «محفظة هذه الدولة» (`payments.md` §3c) | R |
| [since 3.2.0] contacts per country | social page and contact-us editor, «وسائل خاصة بهذه الدولة» (`pages-and-contacts.md` §3) | values M; switch R |
| [since 3.3.0] texts per country: announcement bar, `super` offers strip and footer, contact-us title and text | «نص خاص بهذه الدولة» (`settings-tree.md` §2b) | values M; switch R |
| [since 3.3.0] home page and slider per country | builder and slider screens, «خاصة بهذه الدولة» (`sliders-banners.md` §3e) | start and switch R; edits as the general screen |
| [since 3.3.0] offers per country | offer form, «الدول التي يعمل فيها العرض» (`offers-and-coupons.md` §2b) | M |
| [since 3.3.0] assistant's store information per country | AI settings, «معلومات خاصة بهذه الدولة» (`ai-and-reports.md` §2b) | R |
| [since NEXT-RELEASE] order-alert numbers per country | `/admin/broadcasts?section=whatsapp`, «إشعارات <الدولة>» card (`messaging-and-mail.md` §1b) | M on order |
| stock view per country | `/admin/inventory`, «المخزون في دولة» (read only) | — |

Main-country payment methods are the store's own switches on the payments page («الدولة الرئيسية تستخدم إعدادات الدفع الحالية للمتجر.»). A market's «بوابة الدفع» works only if the store-wide online payment switch is on, the market flag is on, and an active gateway in that country supports its currency («تُعرض بوابة الدفع فقط إذا كانت تدعم عملة هذه الدولة.»). Bank details are the store's for every country; [since NEXT-RELEASE] a non-main market can have its own bank account (`payments.md` §3b), and one without it still shows the store's account. The market's «تحويل بنكي» and «الدفع عند الاستلام» boxes here and on the payments page are the same switches.

## 4. Missing prices

- Products list: «أسعار ناقصة في دول أخرى (N)» filters to products with a missing market price; each shows «سعر ناقص: {countries}». «عرض كل المنتجات» clears it; «كل المنتجات مسعّرة في كل الدول.» when none.
- Product page: notice «غير معروض في كل الدول» with lines «{row} بدون سعر في {country} ولن يظهر هناك.» (up to 8, then «و{count} أخرى.»).
- Version rows: «لا سعر في {country}: هذا الصف لن يظهر هناك.»
- A missing price is a valid state ("not sold there"). Fill it only with a price the merchant gave, or under a conversion policy the merchant approved for that market (`rules.md` §3). Never convert on your own.

## 5. What the visitor sees

- The country is the one chosen in the header switch, else the visitor's location when it is a served country, else the main country.
- Served = the main country plus active markets with a currency, only while the plan allows several.
- Prices, stock, delivery list and payment methods follow that country.
- [since 3.2.0] A country's own contacts, when switched on, follow that country.
- [since 3.3.0] A country's own texts, home page, slider and assistant information, when switched on, follow that country.
- [since 3.3.0] Offers: a percentage offer applies in every country it runs in; a fixed-amount offer only where that country's amount is typed; an offer limited to chosen countries does not exist elsewhere (`offers-and-coupons.md` §1).
- Before 3.3.0: percentage offers apply everywhere; fixed-amount offers only in the main country.
- The old PHP checkout sells in the main country only. (Not verified which checkout a given store uses; check with the merchant before promising checkout in another market.)

## 6. Checks before a multi-country task

1. Read «دول المتجر» and the markets (read only).
2. Note the main country, its currency, each market and currency, and which are «غير معروضة».
3. Never stop a market, change the main country or remove a country unless the merchant orders that exact action.
