# Operating the panel

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. `{locale}` is `ar` or `en`. Labels are «Arabic / English».

Read this once before the first task in a session. It applies to every screen.

## 1. Signing in (the merchant's step)

- Admin sign-in: `/{locale}/admin-login`, title «دخول الإدارة / Admin sign in». Fields «اسم المستخدم», «كلمة المرور», then a captcha; button «دخول / Sign in».
- Captcha: either a Cloudflare check or a picture code «رمز التحقق» with «رمز جديد / New code» (5 characters, valid 10 minutes, one try per code).
- Two-factor step (`?step=2fa`): «التحقق بخطوتين», field «رمز المصادقة», button «تحقق». The step lasts 5 minutes. Five wrong codes in 15 minutes lock the code step for a while («محاولات كثيرة. حاول لاحقاً.»).
- [since NEXT-RELEASE] The five wrong codes in 15 minutes are one budget per administrator, shared with every place that asks for the authenticator code after sign-in (account security, the passkey panel): a lock reached there also locks this sign-in step, and the reverse. During a flood of sign-in attempts on the store, a new visitor of the sign-in page may see the captcha notice «محاولات كثيرة. حاول لاحقاً.» before any code is shown: tell the merchant; it passes within about ten minutes after the flood stops.
- Passkey: «دخول سريع عبر Passkey» (the captcha must be filled first). [since NEXT-RELEASE] If the merchant's security key is not offered, they type their user name (not their e-mail) first; an e-mail in the name field is treated as no name. A refused passkey sign-in shows the sign-in texts: «محاولات دخول كثيرة. حاول مرة أخرى بعد N دقيقة.» / "Too many sign-in attempts. Try again in N minutes." (passkey sign-in has its own limit per network address, separate from password sign-in) or «تسجيل الدخول غير متاح مؤقتاً. حاول لاحقاً.» / "Sign-in is temporarily unavailable. Try again later.": stop and tell the merchant; never retry for them.
- Forgotten password: «نسيت كلمة المرور؟» → `/{locale}/admin-recover` (a code goes to the owner's mailbox).
- **The merchant types the user name, password, captcha, two-factor code and passkey.** The agent never asks for them, never types them, never stores them, and never bypasses or solves a captcha. If the agent's browser session lands on the sign-in page, stop and ask the merchant to sign in.
- Staff accounts sign in at `/{locale}/staff-login` and reach only live chat; they cannot manage the store. A store task needs the merchant's admin session.

Sign-in errors (`?error=`): `invalid` «بيانات الدخول غير صحيحة.», `rate_limit` «محاولات كثيرة. حاول لاحقاً.», `unauthorized` «انتهت الجلسة. سجّل الدخول مجدداً.», `csrf` «انتهت صلاحية النموذج. أعد المحاولة.», `otp` «رمز المصادقة غير صحيح أو منتهٍ.», `turnstile` «فشل التحقق من الروبوت. أعد المحاولة.», `unavailable` «الخدمة غير متاحة حالياً.».

- `login_locked` [since NEXT-RELEASE] «محاولات دخول كثيرة. حاول مرة أخرى بعد N دقيقة.» / "Too many sign-in attempts. Try again in N minutes." (N is 1–60): stop and tell the merchant; they wait, or sign in with a passkey or their other sign-in name (user name or e-mail). Never retry for them.
- `login_unavailable` [since NEXT-RELEASE] «تسجيل الدخول غير متاح مؤقتاً. حاول لاحقاً.» / "Sign-in is temporarily unavailable. Try again later.": tell the merchant; password and passkey sign-in are refused until the store's limiter works again (sessions already signed in still work).

## 2. Session

- An admin session lasts 12 hours from sign-in, whatever the activity. There is no idle warning.
- When it has ended, opening a page sends the browser to the sign-in page with no message, and a form that is saved is lost (forms are not kept as drafts). After signing in again the panel opens the dashboard, not the page you were on.
- Before a long form, check that the session is fresh. After a redirect to sign-in, ask the merchant to sign in, then open the page again and re-enter the values.
- Messages that mean the session ended: «انتهت الجلسة.», «انتهت صلاحية الجلسة.», «طلب غير صالح.», «انتهت صلاحية النموذج. أعد المحاولة.».

## 3. Layout and language

- Every admin page starts with `/ar/admin` or `/en/admin`. Arabic pages are right to left. The screens are the same in both languages.
- Language switch: the links «عربي» / «English» in the top bar (group «تبديل اللغة»). They keep the page and its query, not the `#` part.
- Top bar: «المساعد» (merchant assistant, only with the AI licence; `ai-and-reports.md` §3), «معاينة المتجر / View Store» (opens the storefront in a new tab), the language links, the user name, «أمان الحساب», «خروج / Sign out».
- Sidebar: groups «عام», «الكتالوج», «رقمي», «المبيعات», «المحتوى», «التشغيل», «الإعدادات», «النظام». It can be folded («طي القائمة» / «توسيع القائمة»); on a phone it is a drawer («القائمة» / «إغلاق»). Items the licence or a switch turns off are missing (for example «رقمي» while digital products are off, «الموظفون» without the staff feature).
- A closed licence leaves only «حول / About»: report it, do nothing else.
- Some screens show a plan panel instead of their content (AI settings, AI insights, live chat, employees need Pro). Report it; buying a plan is the merchant's step.

## 4. Saving, notices and errors

- Almost every form is a plain form: press its own save button, the page reloads, and a line at the top (or above the form) says what happened. The URL then carries `?notice=<code>` (success) or `?error=<code>` (failure). Design groups use `?ds_notice=` / `?ds_error=`.
- Read the line after **every** save. Success texts are specific («تم الحفظ.», «تم حفظ الكوبون.», «تم تحديث الحالة.» and so on). An unknown error code shows the screen's generic text, often «تعذر تنفيذ العملية.» or «تحقق من الحقول المطلوبة.»: then reload the screen and check what was actually saved before trying again.
- Screens with several forms (product edit, payments, countries, design sections) save each form separately. Saving one form does not save the others.
- After a save, reload and read the value back. Never report a change you did not read back.

## 5. Confirmations

Know which actions ask first and which do not:

- **In-page confirm panel**: the first click on a delete button opens a small panel with the message and two buttons. On many screens these buttons are in English even on the Arabic panel: **"Confirm"** and **"Cancel"** (orders, customers, discounts, digital products, cards and codes, employees, pages, sliders). "Confirm" deletes.
- **Dialogs with Arabic buttons**: products and taxonomy («حذف نهائي» / «تراجع»), delivery («حذف نهائي» / «تراجع», and «حذف جميع المدن والمناطق» needs the word «حذف» typed), super blocks («نعم، احذفه» / «إلغاء»), mailbox delete.
- **Browser dialogs** (`window.confirm`): option template delete, passkey revoke.
- **Tick box in the form**: stop market, payment gateway delete.
- **No confirmation at all** (one click acts): order status «تحديث» / «تحديث الحالة» (and it can message the customer), «إرسال فاتورة», specification delete, close the store for maintenance, live chat «مسح الكل», broadcast send, gateway «تشغيل» / «إيقاف», customer password «تغيير», employee «تفعيل» / «إيقاف», hide / publish toggles, removing an offers-strip message or a slider element.

Never press a button from the last list unless the task names that action and its target.

## 6. Unsaved-changes guard

Only five screens warn before leaving with unsaved edits: General settings, Visual identity, Social links, Countries, Invoice. The browser shows its own leave-page prompt («لديك تغييرات غير محفوظة. هل تريد مغادرة الصفحة؟»). It fires on reload, closing the tab or a full page load, not always on a link inside the panel. On every other screen, unsaved edits are lost silently: save before you move on.

## 7. Lists, search and pages

- Search boxes filter by text and need «بحث / Search»; «إعادة تعيين / Reset» clears.
- Page size and paging differ by screen: products 10, 20 (default) or 50 per page with «السابق» / «التالي» and «عرض {from}–{to} من {total}»; orders and customers 50 per page with «صفحة N من M» and ← / → ; taxonomy lists 10 rows. Always check the last page before saying "not found".
- No screen has bulk edit. Only delivery has a bulk delete, and only inventory has an export («تصدير Excel»).

## 8. Uploads

| Kind | Accepted | Size | Recommended frame (guidance only) |
|---|---|---|---|
| Product, digital product or card picture | JPEG, PNG, WebP (by content); no GIF, SVG, HEIC or animation | 10 MB, 8000 px a side, 32 MP | 1:1, 1200 × 1200 |
| Category picture | same | same | 3:2, 1200 × 800 |
| Brand picture | same | same | 4:3, 800 × 600 |
| Slider picture | same | same | 8:3, 1920 × 720 (designer: per frame setting) |
| Super banners, category banners, dark logo | PNG, JPEG, WebP | 9 MB | wide banner 1440 × 371, phone 750 × 563 |
| Store icon (the logo) | image | 10 MB | none given |
| Invoice logo | PNG, JPEG, WebP | not stated | none given |
| Product video | MP4 (H.264), sound removed | 30 MB, 15 s, 5 per product | 4:5, 1080 × 1350 |
| Slider video | MP4 or MOV | 30 MB, 60 s | — |
| Live-chat reply picture | JPG, PNG, WebP, HEIC | 5 MB | — |

The server re-encodes pictures to WebP (longest side 2400 px). A shape warning (more than 8 % off the frame) never blocks. Prepare files in a scratch folder, never in the merchant's originals.

## 9. Checking the result on the storefront

- Use «معاينة المتجر» or the store address: `/{locale}` (home), `/{locale}/products/{id}`, `/{locale}/catalog`, `/{locale}/offers`, `/{locale}/pages/{slug}`, `/{locale}/cart`.
- Check both languages, a phone width (about 375 px) and, for multi-country stores, each market with the country switch in the header.
- **Caches.** The storefront, Cloudflare and the browser can keep an old page or an old script for some hours (on the platform's development and preview sites up to about 4 hours). Before reporting that a change did not appear or that a page looks broken, reload hard (Ctrl+Shift+R / Cmd+Shift+R) or open a private window, and check the admin value again. (From the platform team; not in the source.)
- Do not place a real order, add a review or send a contact message on the storefront to "test" unless the merchant asks.

## 10. Reading the platform version

`/{locale}/admin/updates` (sidebar «حول / About»): «اسم المنتج», «الإصدار المثبّت / Installed version», «حالة التحديث». Read it at the start of a task and name it in the report. Do not press «تحديث الآن».

## 11. When the panel differs from this skill

Where the newest skill still differs, the panel wins. Do not guess a label, a field or a rule:

1. Stop on the step that differs.
2. Make sure you are on the newest skill (`SKILL.md` §6). If the newest skill still differs from the panel, the panel wins.
3. If the difference is only a label or a position and the meaning is plain, continue and note it.
4. If a button, field or rule is missing, new, or acts differently (more or less dangerous), do not press it: report the screen, what the skill says, what the panel shows, and the installed version, and ask the merchant.
5. Put every difference in the report so the skill can be updated.
