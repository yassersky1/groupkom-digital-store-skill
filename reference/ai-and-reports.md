# Dashboard, reports and the AI tools

Checked for skill 2.1.0 against the platform source of release 3.3.0, in code, not in a signed-in session. Parts marked with a release exist only from that release on (`SKILL.md` §6). Labels are «Arabic / English». Classes as in `settings-tree.md`.

## 1. Dashboard — `/{locale}/admin`

Read only, fixed period of the last 30 days (no period choice, no export). Cards: revenue, orders and average order with "vs previous period"; «بانتظار الإجراء» (links to orders); daily revenue and orders charts («عرض البيانات كجدول» shows the numbers as a table); «توزيع حالات الطلبات»; «صحة المخزون»; customers, new customers, online now; «أحدث الطلبات» (6); «الأكثر مبيعاً» (5); «معلومات النظام».

- [since NEXT-RELEASE] «معلومات النظام» also shows the disk that holds the store's files: «المساحة المستخدمة / Disk used» (used of total, with the percentage and a bar) and «المساحة المتاحة / Disk free». When free space is under 10 % of the disk or under 2 GB, both rows turn amber and the free row adds «المساحة منخفضة / low space». When the server cannot read the disk, one row «مساحة القرص / Disk space» says «غير متاحة / Not available»; that is not an error in the store. Read only: report the figures (and the warning) to the merchant when asked or when the warning shows; never delete pictures, products, files or anything else to free space, and do not guess a cause. Freeing space or a larger disk is for the merchant and their host.

For a report the merchant asks for ("sales this month", "best sellers"), read these cards and tables, say the period is the last 30 days, and do not compute figures the panel does not show. For other periods, count from the orders list and say it was counted by hand.

Other read-only sources: inventory (`ui-tree.md` §8, «تصدير Excel» downloads the stock list), online now (`orders-and-customers.md` §7), AI insights (§4).

## 2. AI settings — `/{locale}/admin/ai-settings` (needs the AI feature, Pro)

Title «المساعد الذكي», tabs «الإعدادات» and «الإحصاءات والأسئلة». Save sends the whole form. Class: **R** for every field (it changes what an automated assistant tells customers); the API key is the merchant's secret.

| Section | Fields |
|---|---|
| «تشغيل المساعد» | «تشغيل المساعد في اللايف شات» (switch); assistant name (60) |
| «الاتصال بالمزوّد» | provider: Google Gemini, OpenAI, Anthropic Claude; «مفتاح API» (**secret: merchant only**, never shown back); «معرّف الموديل» (free text, 120: letters, digits, `.`, `-`, `_`); «اختبار الاتصال» (tests the form values without saving; one small paid request) |
| «أمثلة جاهزة» | ready texts for store information (delivery, returns, payment, contact, warranty) and tone; `[[blanks]]` must be filled before saving |
| «معلومات المتجر» | entries «الموضوع» (160) and «المعلومة» (4000), up to 60; «إضافة بند», «حذف البند» |
| «الأسلوب والسلوك» | «كيف يتحدث المساعد» (12000); fixed safety rules always apply on top |
| «المحادثة مع العملاء» | hand-off: «عند طلب العميل أو عندما لا يعرف المساعد الجواب» or «لا يحوّل أبداً»; replies per conversation per hour 3–200; cart suggestions switch |
| «أدوات محتوى المنتجات» | information only |
| «إعدادات متقدمة» | temperature 0–2; max tokens |
| «مساعد لوحة التحكم» | mode «أسئلة وتغييرات بتأكيد», «أسئلة فقط», «متوقف»; messages per hour per account 5–200 (default 40) |

Store information must come from the merchant (rule 5 of SKILL.md: never invent policies, delivery times or warranties). The agent may draft entries from what the merchant wrote and show them before saving.

## 2b. [since 3.3.0] Store information per country (stores serving two or more countries)

In the «معلومات المتجر» card a picker «الدولة / Country»: «عام / General» plus each served country (main marked «الرئيسية»), with the line ««عام»: المعلومات التي يجيب منها المساعد عملاء كل دولة لم تُفعَّل لها معلومات خاصة.» and, when some have their own, «دول لها معلومات خاصة: {names}.». Shown only while two or more countries are served and the database has the update (otherwise «معلومات المتجر لكل دولة تحتاج تحديث قاعدة البيانات. تعمل المعلومات العامة كالمعتاد.»). «عام» is the usual page.

- `?country=KW` shows the picker, the line «الاتصال بمزوّد الذكاء الاصطناعي وأسلوب الرد وباقي الإعدادات واحدة في كل الدول؛ عدّلها من «عام».» («العودة إلى «عام»»), and one card «معلومات المتجر في {c}» / "Store information in {c}".
- Switch «معلومات خاصة بهذه الدولة» / "This country has its own store information" (default off). Off: the assistant answers that country's customers from the general entries, listed read-only under «ما يجيب منه المساعد عملاء {c} الآن (المعلومات العامة):». On: only that country's entries, never mixed with the general ones; an empty list makes the assistant say the store has not given that information («القائمة فارغة: سيقول المساعد لعملاء {c} إن المتجر لم يذكر هذه المعلومة.»). Switching off keeps what was written.
- **First switch-on** with an empty list asks «كيف تريد أن تبدأ معلومات {c}؟»: «ابدأ بنسخة من المعلومات العامة (N)» / "Start from a copy of the general entries (N)" (copies the general entries into the form as independent rows; editing them never changes the general list) or «ابدأ بقائمة فارغة» / "Start empty". Both only fill the form: nothing is saved until «حفظ»; a save without a choice is refused («اختر أولاً: نسخة من المعلومات العامة أو قائمة فارغة.»).
- Same editor and limits as the general list (up to 60 entries, «الموضوع» 160, «المعلومة» 4000, `[[blanks]]` filled before saving); the ready examples here add entries to that country's list only. The instructions field «كيف يتحدث المساعد» stays one for every country: do not put a country's facts there.
- Notices: «تم حفظ معلومات هذه الدولة.»; «حُفظت النسخة التي أرسلتها. ما عدّلته أثناء الحفظ لم يُحفظ بعد: اضغط «حفظ» مرة أخرى.». **Revision conflict** (`knowledge_stale`): «حفظ شخص آخر معلومات هذه الدولة بعد أن فتحت الصفحة، فلم يُحفظ شيء. تعديلاتك ما زالت هنا: انسخها، ثم أعد تحميل الصفحة وأضفها.»: nothing was saved and the edits stay on screen; tell the merchant, do not reload over them. Other errors: «كل معلومة تحتاج عنواناً ونصاً (العنوان حتى 160 حرفاً والنص حتى 4000)، وحتى 60 بنداً.», «بقيت فراغات [[...]] لم تُملأ في البنود. املأها ثم احفظ.», «هذه الدولة لم تعد من دول البيع في المتجر.», «المتجر يبيع في دولة واحدة الآن؛ المعلومات العامة هي المستعملة.».
- The customer's country is the storefront's country of the chat (else the main country); text the customer types never selects a country. The mobile app's chats are answered for the main country.
- **Class: R**, like every AI setting; switching a country's own information on or off, and its first start, change what the assistant tells that country's customers.

## 3. Merchant assistant («المساعد» in the top bar)

Shown with the AI licence while the store is open. Panel «مساعد المتجر», box «اسأل عن المبيعات أو الطلبات أو المخزون…», «إرسال», «مسح المحادثة», usage «{used} من {cap} رسالة هذه الساعة». Messages up to 2000 characters. Every message is a paid provider request.

- It reads sales, best and slow products, orders, products, stock, coupons and customer counts.
- In «أسئلة وتغييرات بتأكيد» mode it can propose a price, stock or visibility change, or a coupon. A proposal changes nothing until «تأكيد التغيير» (valid 15 minutes, up to 20 items; refused as stale if the product changed meanwhile).
- An agent working in the browser does not need it and must not press «تأكيد التغيير» on a proposal unless the merchant ordered that exact change. Its numbers are a convenience: check them on the real screen before reporting.

## 4. AI insights — `/{locale}/admin/ai-insights`

Read only, no provider cost. Title «إحصاءات المساعد الذكي». Periods «اليوم», «آخر 7 أيام», «آخر 30 يوماً». Conversations, replies, hand-offs, errors, speed, tools used, daily trend, and the unanswered questions («أسئلة لم يجب عنها»; stored without the customer's identity, kept 30 days). Per question: «أضف إلى معلومات المتجر» (prefills an entry on the settings tab; R, saving it changes the assistant), «فتح المحادثة», «تجاهل» (R, no confirmation).

[since 3.3.0] In a multi-country store a question shows **once per store-information list**, each card with its own add and dismiss: «الدولة / Country» (the countries it was asked in; «غير معروفة» / "Unknown" for questions without a country, which belong to General) and «تُضاف الإجابة إلى / Answer goes to»: «معلومات {c}» for a country whose own list is on, else «المعلومات العامة». The add button is then «أضفها إلى معلومات {c}» / "Add to the information for {c}" (opens that country's card) or «أضف إلى معلومات المتجر» (General). Saving the entry with an answer removes the question from that list only.

## 5. Writing and translation helpers

- Product «مساعد الكتابة» (`ui-tree.md` §4): drafts only; nothing is saved until the form's Save; up to 60 requests an hour per store; paid.
- The Arabic-to-English helper on names and descriptions sends the text to the AI provider (or a machine translator).
- Use them only when the merchant asks for drafts or translations, and read every result.
