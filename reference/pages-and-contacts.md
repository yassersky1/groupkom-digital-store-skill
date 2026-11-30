# Pages and contact details

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. `{locale}` is `ar` or `en`. Labels are the panel's text as «Arabic / English».

Two things share one idea: a page is a text page of the store, and contact details are the values that point customers to the store. Some contact details live on the **contact-us page**, some in the **social settings**, and some in the **design settings**. Read this file before you enter or change any of them.

Rule: changing a page or a contact detail is allowed only when the merchant names the page or the field and the new value. Hiding a page is also a change. **Hiding «تواصل معنا» removes the contact page at once, and the contact-us values stop feeding the `super` top bar (when its own phone and e-mail fields are empty) and new invoices (which then fall back to the social WhatsApp and the sender address)**, so never hide it without an explicit order naming it. Invoices already issued keep their values.

## 1. Pages

### 1a. Pages list — `/{locale}/admin/pages`

- Title «الصفحات / Pages». Button «صفحة جديدة / New page» → `/admin/pages/new`.
- Columns: ID, «المعرّف (slug)», «العنوان (عربي)» (in English: "Title (English)"), الترتيب / Sort order, نشط / Active, الإجراءات / Actions. A system page shows «صفحة نظام / System page» next to its slug.
- Per row: «إخفاء / Hide» (when published) or «نشر / Publish» (when hidden): acts at once, no confirmation. «تعديل الصفحة / Edit page». **«حذف / Delete»** appears only on pages that are not system pages, with the confirmation «تأكيد الحذف؟ لا يمكن التراجع.»
- No search, filter, reorder or preview. Order: sort order first, then newest first.

### 1b. New page — `/{locale}/admin/pages/new`

Save: «حفظ / Save». Back: «رجوع / Back».

| Panel label | Key | Required | Rules |
|---|---|---|---|
| المعرّف (slug) / Slug | `slug` | yes | lowercase letters, digits and hyphens only (the browser blocks anything else); up to 120 characters; unique per store (a duplicate is refused with «تعذر الحفظ») |
| العنوان (عربي) / Title (Arabic) | `title_ar` | yes | up to 220 characters |
| العنوان (إنجليزي) / Title (English) | `title_en` | yes | up to 220 characters |
| المحتوى (عربي) / Content (Arabic) | `content_ar` | no | long text |
| المحتوى (إنجليزي) / Content (English) | `content_en` | no | long text |
| عنوان الميتا (عربي/إنجليزي) / Meta title | `meta_title_ar`, `meta_title_en` | no | up to 255 characters |
| وصف الميتا (عربي/إنجليزي) / Meta description | `meta_description_ar`, `meta_description_en` | no | long text |
| الترتيب / Sort order | `sort_order` | no | number, default 0 |
| نشط / Active | `is_active` | no | default on |

The new-page form also has the «بيانات التواصل» contact block (§2). Created pages are never system pages. Auto-translation from Arabic to English is on by default in the title; the content translation is off.

### 1c. Edit page — `/{locale}/admin/pages/{id}`

- The same fields, filled in. An unknown id gives a 404.
- **System pages:** the slug is read-only (it cannot be renamed). Delete is hidden.
- The contact details block is shown on every page. Only the contact-us page has the country picker and the note that it needs a database update.
- Buttons: «رجوع / Back», «حفظ / Save», «حذف / Delete» (not on system pages).
- Messages: «تم الإنشاء.», «تم الحفظ.», «تم تحديث الحالة.», «تم الحذف.», «لا يمكن حذف صفحات النظام.», «تعذر الحفظ.», «انتهت الجلسة.»

### 1d. System pages

Four pages exist from the start, marked as system pages:

| Slug | Arabic title | English title |
|---|---|---|
| `about-us` | من نحن | About Us |
| `privacy-policy` | سياسة الخصوصية | Privacy Policy |
| `terms-conditions` | الشروط والأحكام | Terms & Conditions |
| `contact-us` | تواصل معنا | Contact Us |

- They cannot be deleted (the server refuses) and cannot be renamed. Their title, content, meta, contact details, sort order and status stay editable.
- Missing system pages are created again automatically when the admin or the storefront loads.
- **Only `contact-us` has special code**: the contact page, the fallback for the top-bar contact (super design, used when the header's own phone and e-mail fields are empty), and the invoice's contact-us details. Hiding `contact-us` removes the page and those fallbacks; the social links are not affected. On the per-country editor the page is called «اتصل بنا» («بيانات صفحة «اتصل بنا» في {c}»).
- The other three appear only in the footer's page links.

### 1e. Storefront

- Address: `/{locale}/pages/{slug}`. The slug is lowercased and non-letters become hyphens.
- A published page shows its title (as h1) and its content. With no content: «لا يوجد محتوى لهذه الصفحة حالياً.»
- The contact section is shown when the slug is `contact-us`, or whenever the page has any channel or map. Empty: «لم يتم إدخال وسائل تواصل بعد.»
- An unpublished or unknown page gives the normal 404 page (not the «الصفحة غير متاحة» panel).

### 1f. Where page links appear

- Footer column «صفحات المتجر / Store pages» (all designs): every published page, in sort order, labelled with the title for the reader's language. Duplicates are removed.
- The `super` footer's pages column: up to 8 links.
- The top bar of the `super` design shows the phone and e-mail, not a page link. (The admin header settings have a link «فتح صفحة «تواصل معنا»» that opens the editor.)
- The header menu does not list pages.
- Mobile app: `/api/v1/pages` (list) and `/api/v1/pages/contact` (the contact page).

## 2. Contact details

Each row says where the value is typed, its key, its limit, and every place it shows.

| Detail | Typed at | Key (limit) | Shown on |
|---|---|---|---|
| Social links, general: واتساب (رقم دولي، مثل 97450000000) / WhatsApp, إنستغرام / Instagram, فيسبوك / Facebook, إكس (تويتر) / X, سناب شات / Snapchat, يوتيوب / YouTube, تيك توك / TikTok | `/admin/settings/social` («التواصل / Social») | `social_whatsapp` (60), `social_instagram`, `social_x`, `social_snapchat`, `social_youtube`, `social_tiktok` (120), `social_facebook` (255) | footer column «وسائل التواصل / Social»; the `super` footer «تابعنا / Follow us» when enabled; the floating social dock (bottom right, every design, the only floating WhatsApp); the mobile config; the invoice phone fallback |
| Contact-us e-mail: البريد / Email | `/admin/pages/{contact-us}` → «بيانات التواصل / Contact details» | `contact_email` (191) | top-bar e-mail (super only); the invoice's e-mail and «ISSUED BY» box; the contact page mail link; mobile contacts |
| Contact-us WhatsApp: واتساب / WhatsApp | same block | `contact_whatsapp` (60) | top-bar phone (super only); the invoice phone (replaces the social WhatsApp when set); the contact page; mobile contacts |
| Contact-us social handles: فيسبوك, إنستغرام, إكس, سناب شات, يوتيوب, تيك توك | same block | `contact_facebook_url` (255), `contact_instagram`, `contact_x`, `contact_snapchat`, `contact_youtube`, `contact_tiktok` (120) | the contact page only (and mobile). These are separate from the social settings, so the footer and the contact page can show different values |
| Google map: خريطة جوجل (paste the embed code or the link from Share → Embed a map) | same block | `contact_map_embed_url` | the contact page as an iframe «موقعنا على الخريطة». Only a Google embed link (`www.google.com`, `google.com` or `maps.google.com` with a path starting `/maps/embed`) shows as a map; any other link shows as a plain link «الخريطة / Map» |
| Contact-us body text: المحتوى / Content | the contact-us page content | `content_ar`, `content_en` | the contact page body (mobile falls back to the other language) |
| Page title | page form | `title_ar`, `title_en` (220) | the page heading; the footer link label |
| Sender e-mail and name: «تعيين كمُرسِل / Use as sender» on the mailbox page; or the legacy «بريد المرسل / From email», «اسم المرسل / From Name» | mailbox page (R) | `email_from_email` (191), `email_from_name` | the From address of outgoing mail; the invoice e-mail fallback when the contact-us e-mail is empty |
| Top-bar phone and e-mail (super design) | `/admin/settings/design/header`, top-bar group «رقم الهاتف / Phone number» (30), «البريد الإلكتروني / E-mail» (120), with the switches «إظهار رقم الهاتف» and «إظهار البريد الإلكتروني» and «إظهار الشريط العلوي» | `topbar_phone`, `topbar_email`, `show_phone`, `show_email`, `topbar_enabled` | the super header. A typed value that is not valid shows nothing |
| Manager and staff WhatsApp: «هاتف المدير / Manager phone», «هواتف الموظفين (سطر لكل رقم)» | Messaging, WhatsApp (R for the key; the numbers are M) | `wa_manager_phone`, `wa_staff_phones` | not on the storefront: staff alerts for new orders and the admin login alert |

Not found anywhere in the store as fields of their own: opening hours, a store address, a support phone (the map is the contact-us field above). Do not invent them: ask the merchant to add them as a page content or report that they are not supported.

## 3. Per-country contacts (when the store sells in 2 or more countries)

- **Two switches, one per part**, each labelled «وسائل خاصة بهذه الدولة / This country has its own contacts»:
  - social links: on the social settings page, under the country picker;
  - contact-us details: on the contact-us editor, under the country picker.
- The picker shows only when the store serves two or more countries and its database has the per-country table (stores on release 3.1.3 or older do not have it). A single-country store has no picker and uses the general values.
- **Switch off:** the country shows the general values. What was typed for that country is kept and shows again when the switch is turned on. The form says «ما يظهر في {c} الآن (الوسائل العامة)».
- **Switch on:** the country shows only its own values. **An empty field is hidden there, with no fallback** to the general value. The form says «الحقل الفارغ لا يظهر في {c}، ولا تُستعمل مكانه القيمة العامة».
- The country is the request's country (or the country the visitor's location gives), else the main country.
- Where it applies:
  - social links: the storefront footer, the dock, the mobile config and the invoice;
  - contact-us details: only the contact page, mobile and the legacy page. Title and text stay shared.
  - top bar (super only): when the contact part is on and the contact-us page is published, the top bar shows that country's contact-us phone and e-mail; when it is unpublished, both are empty for that country.
  - invoice: the order's country is used. The phone is blank when the contact part is own and the social part is not; the contact-us phone replaces the social WhatsApp when it is set. The e-mail is the contact-us e-mail; the sender address is used only in the general mode and when the e-mail is empty. An invoice is a snapshot: it keeps the values from the day it was issued.
- Empty general values: a social link or channel with no value is left out everywhere.

## 4. What to do with a contact request

1. Ask which page or which detail, and which country if the store has more than one.
2. Check the current value in the panel and show it to the merchant before changing it.
3. Change only the named field. Save. Reload the screen and check the value.
4. Check the storefront: the footer, the contact page, and the top bar for the super design, in both languages.
5. Never hide, delete or rename a page, and never switch a country's own contacts on or off, unless the merchant gives that exact order.
6. Report the field, the old value, the new value and the surfaces you checked.

## 5. Known differences between the admin screens

- The Next editor shows the contact block on every page. The legacy editor shows it only on the contact-us page. Use the Next editor.
- The contact-us WhatsApp and the general WhatsApp can differ. The invoice uses the contact-us value when it is set.
- In the general mode, an invoice can print the sender address as the store e-mail when the contact-us e-mail is empty.
- The general social fields have no length check in the server; the database column limits apply. Keep values within the limits above.
- Map links that are not the embed form do not show as a map.
