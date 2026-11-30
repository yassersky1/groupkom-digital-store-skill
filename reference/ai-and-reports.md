# Dashboard, reports and the AI tools

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. Labels are «Arabic / English». Classes as in `settings-tree.md`.

## 1. Dashboard — `/{locale}/admin`

Read only, fixed period of the last 30 days (no period choice, no export). Cards: revenue, orders and average order with "vs previous period"; «بانتظار الإجراء» (links to orders); daily revenue and orders charts («عرض البيانات كجدول» shows the numbers as a table); «توزيع حالات الطلبات»; «صحة المخزون»; customers, new customers, online now; «أحدث الطلبات» (6); «الأكثر مبيعاً» (5); «معلومات النظام».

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

## 3. Merchant assistant («المساعد» in the top bar)

Shown with the AI licence while the store is open. Panel «مساعد المتجر», box «اسأل عن المبيعات أو الطلبات أو المخزون…», «إرسال», «مسح المحادثة», usage «{used} من {cap} رسالة هذه الساعة». Messages up to 2000 characters. Every message is a paid provider request.

- It reads sales, best and slow products, orders, products, stock, coupons and customer counts.
- In «أسئلة وتغييرات بتأكيد» mode it can propose a price, stock or visibility change, or a coupon. A proposal changes nothing until «تأكيد التغيير» (valid 15 minutes, up to 20 items; refused as stale if the product changed meanwhile).
- An agent working in the browser does not need it and must not press «تأكيد التغيير» on a proposal unless the merchant ordered that exact change. Its numbers are a convenience: check them on the real screen before reporting.

## 4. AI insights — `/{locale}/admin/ai-insights`

Read only, no provider cost. Title «إحصاءات المساعد الذكي». Periods «اليوم», «آخر 7 أيام», «آخر 30 يوماً». Conversations, replies, hand-offs, errors, speed, tools used, daily trend, and the unanswered questions («أسئلة لم يجب عنها»; stored without the customer's identity, kept 30 days). Per question: «أضف إلى معلومات المتجر» (prefills an entry on the settings tab; R, saving it changes the assistant), «فتح المحادثة», «تجاهل» (R, no confirmation).

## 5. Writing and translation helpers

- Product «مساعد الكتابة» (`ui-tree.md` §4): drafts only; nothing is saved until the form's Save; up to 60 requests an hour per store; paid.
- The Arabic-to-English helper on names and descriptions sends the text to the AI provider (or a machine translator).
- Use them only when the merchant asks for drafts or translations, and read every result.
