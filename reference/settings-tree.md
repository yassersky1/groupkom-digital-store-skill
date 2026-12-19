# Settings tree

Checked for skill 2.1.0 against the platform source of release 3.3.0, in code, not in a signed-in session. Parts marked with a release exist only from that release on (`SKILL.md` §6). `{locale}` is `ar` or `en`. Labels are the panel's text as «Arabic | English».

Each field and button has a class:

- **M (merchant):** the agent may change it when the merchant names that setting and that change. Confirm the exact value before saving.
- **R (restricted):** only on the merchant's explicit order in that message, naming the action and its target (see SKILL.md rule 3). Used for actions that delete, send something outward, change checkout or payments, or change staff. A secret, password or code inside an R action is always typed by the merchant, never by the agent.
- **O (never):** never done by an agent, whatever the order. Platform-owner actions (the fixed copyright line, release prepare, publish and promote) and the merchant's own credential and money steps (sign-in, passwords, two-factor, passkeys, buying or renewing the licence, installing an update).

These three classes are used in every reference file.

Before any setting change, check §19: some actions are forbidden without an explicit order, and some act at once and cannot be undone.

## 1. The hub

Sidebar: «الإعدادات / Settings» → `/{locale}/admin/settings`. The hub (`أقسام الإعدادات / Settings sections`) links to:

- إعدادات عامة / General → `/admin/settings#settings-general`
- الهوية البصرية / Visual identity → `/admin/settings/branding` (its page title is «ألوان الواجهة / Storefront colors»)
- one entry per design section, only for sections the active design uses (§4)
- فاتورة المتجر / Invoice branding → `/admin/settings/invoice`
- التواصل / Social → `/admin/settings/social`
- [since 3.5.0] التسويق والتحقق / Marketing & verification → `/admin/settings/marketing` (§5b)
- الدول / Countries → `/admin/settings/countries`
- تسجيل العملاء / Customer sign-up → `/admin/settings/customer-sign-in`
- البريد الإلكتروني / Email → `/admin/email` (R; `messaging-and-mail.md` §3)
- إعدادات الدفع / Payments → `/admin/payments` (mixed; `payments.md`)
- الذكاء الاصطناعي / AI settings → `/admin/ai-settings` (R, only with the AI feature; `ai-and-reports.md`)

Old bookmarks `#settings-invoice`, `#settings-countries`, `#settings-social` and `#settings-branding` redirect to the new routes. `/admin/settings/selling-countries` redirects to `/admin/settings/countries`.

## 2. Store settings — `/{locale}/admin/settings`

Title: إعدادات المتجر / Store settings.

**Maintenance card**
- Shows the store status.
- «إغلاق المتجر للصيانة / Close store for maintenance» (R, **DANGER**): no confirmation. Visitors see a maintenance page, and new orders stop. The admin stays available. Only when the merchant asks for it in those words.
- «إعادة فتح المتجر / Reopen store» (M).

**Digital products**
- «بيع المنتجات الرقمية (الأكواد والبطاقات الرقمية) / Sell digital products (codes and digital cards)» (M): one switch, default on. Switching it off hides digital products in the whole store, and nothing is deleted («تم إيقاف المنتجات الرقمية. لم يُحذف شيء.»). Save button: حفظ. See `digital-products.md`.

**General form** — button «حفظ التغييرات / Save Changes»
| Panel label | Key | Class | Required |
|---|---|---|---|
| اسم المتجر (عربي) / Store name (Arabic) | `site_name_ar` | M | yes |
| اسم المتجر (إنجليزي) / Store name (English) | `site_name_en` | M | yes |
| أيقونة المتجر / Store icon | `site_icon` | M | no (image file, up to 10 MB; this is the logo the storefront header uses; no recommended frame is given) |
| المنطقة الزمنية للمتجر / Store time zone | `store_timezone` | M | yes (default Asia/Riyadh; needs a database update) |

- [since 3.2.0] «أيقونة المتجر» is also the browser-tab icon.
- [since 3.5.0] «أيقونة المتجر» is also the logo on every invoice (HTML, PDF, e-mail). Changing it changes the header, the tab icon and newly issued invoices together: say so to the merchant.

**Home sections order** — heading «واجهة المتجر / Storefront sections» (M): drag, or «تحريك لأعلى / Move up» and «تحريك لأسفل / Move down». Each row has a «ظاهر / Published» switch: العلامات / Brands, العروض / Offers, المميزة / Featured, الأحدث / Latest, أقسام المتجر / Store sections. The digital row is fixed and links to the digital card. **Once the advanced home builder has been saved, this order no longer changes the home page**: use the builder (`sliders-banners.md` §3). The builder is available on Signature and [since 3.7.1] on the other four paid Pro designs.

**Announcement bar** — «شريط الأخبار / Announcement bar» (M)
- إظهار شريط الأخبار / Show the announcement bar (switch). Turning it on needs text.
- النص بالعربية / Arabic text (200 characters)
- النص بالإنجليزية / English text (200 characters)
- رابط (اختياري) / Link (optional): a site path or an http(s) address, up to 500 characters
- سرعة حركة شريط الأخبار / Announcement speed: 20 to 160 px per second, default 60; presets بطيئة / Slow, عادية / Normal, سريعة / Fast
- The bar's colours are set on the visual identity page. Under the super design, the offers strip replaces this bar (`sliders-banners.md` §4).
- [since 3.3.0] Per country (§2b): with two or more countries served, the panel has the country picker; `?country=KW` shows only that country's card «شريط الإعلان في {c}» / "Announcement bar in {c}" with the same fields and its own «حفظ». Colours stay one for every country («ألوان الشريط من الهوية البصرية، وهي واحدة في كل الدول.»). Errors: «اكتب نص الإعلان، أو أطفئ الشريط لهذه الدولة.», «رابط الإعلان يجب أن يكون مسارًا في المتجر أو رابطًا يبدأ بـ http(s).».

**Product suggestions** — «اقتراحات المنتجات / Product suggestions» (M), save «حفظ الاقتراحات / Save suggestions» (needs a database update):
- «عملاء اشتروا أيضاً» في صفحة المنتج / "Customers also bought" on the product page
- «بدائل متوفرة» عند نفاد المنتج / "Available alternatives" when sold out
- اقتراحات في صفحة السلة / Suggestions on the cart page

## 2b. [since 3.3.0] Per-country texts (stores serving two or more countries)

The text the merchant types can differ per country on four screens: the announcement bar (§2), the `super` offers strip (`/admin/settings/design/header`), the `super` footer details and link columns (`/admin/settings/design/footer`) (`design.md` §4, §7), and the contact-us page title and text (`pages-and-contacts.md` §3b). No new page or sidebar entry.

- **Picker** «الدولة / Country»: «عام / General» plus each served country (the main one marked «الرئيسية / main»). Shown only while two or more countries are served and the database has the update; otherwise the screen is exactly the general one (a store whose database lacks it shows «النص الخاص بكل دولة يحتاج تحديث قاعدة البيانات. يعمل النص العام كالمعتاد.»). «عام» is the general form, with the line ««عام»: النص الذي يظهر في كل دولة لم يُفعَّل لها نص خاص.».
- **A country's card** (heading «{part} في {c}», e.g. «شريط العروض في الكويت»): the switch «نص خاص بهذه الدولة / This country has its own text» (default off, also for a newly added country) and a status line: «يرى المتسوّق في {c} الآن النص العام للمتجر (أدناه).» (off) or «يرى المتسوّق في {c} النص المكتوب هنا فقط.» (on).
  - Off: the general text is shown read-only under «ما يظهر في {c} الآن (النص العام):». Switching off keeps what was typed for the country.
  - On: the same fields as the general form. «الحقل الفارغ يبقى فارغًا في {c}، ولا يُستعمل مكانه النص العام.» There is no per-field fallback.
- **Starting values.** A country with nothing saved starts with every content field empty (texts, links, lists, pictures, dates; the announcement text and link; the page title and body), never the general text. Look-and-feel choices start as the general ones (strip source and motion, seconds, payment marks, social icons, the announcement's on/off and speed).
- **«ابدأ من النص العام» / "Start from the general text"** fills the fields with the general text in the browser only («لا يُحفظ شيء حتى تضغط «حفظ».»), with «تراجع / Undo». Use it only when the merchant wants the general text as a base, then change what differs (for example "200 QAR" → "20 KWD").
- **Save** «حفظ» on the card; notice «تم حفظ النص لهذه الدولة.». Errors: «هذه الدولة لم تعد من دول البيع في المتجر.», «المتجر يبيع في دولة واحدة الآن؛ النص العام هو المستعمل.», «هذا النص واحد في كل الدول.», «إحدى القيم غير صالحة. راجع الحقل ثم احفظ.», «النص أطول من المسموح.». `super` cards need the paid Pro plan: «هذا التصميم يتطلب الباقة الاحترافية المدفوعة، لذلك لا يمكن حفظ نصوصه الآن.».
- **Which country a visitor gets**: the storefront's country, else the main country. The mobile app and the older storefront pages show the main country's text.
- **Not per country**: the `super` top bar and menu («الشريط العلوي والقائمة واحدة في كل الدول؛ عدّلهما من «عام».»), store name and logo, announcement colours, the contact page meta fields, other pages, the copyright line.
- **A country that cannot be edited now**: the page shows only «لا يمكن تعديل هذه الدولة الآن: …» and «افتح «عام»», no form (`pages-and-contacts.md` §3).
- **Class**: the texts of a country are M when the merchant names the country, the field and the value. Switching a country's own text on or off is **R** (it changes what that country's customers see), as for the per-country contacts.

## 3. Visual identity — `/{locale}/admin/settings/branding`

Page title «ألوان الواجهة / Storefront colors». Save: «حفظ التغييرات / Save Changes».

- **Design library** (radio `storefront_design`, M): the designs. [since 3.7.1] The five advanced designs require paid Pro. Earlier releases applied this rule to Signature only. A locked choice links to the plans page (O: buying a plan is the merchant's step). Full detail: `design.md`.
- **Dark mode for visitors** «النمط الليلي للزوار» (switch «السماح للزوار بالنمط الليلي», M, default on).
- **Colours** (M), each as #RRGGBB, grouped by role (page and sections, text, buttons, links and prices, cards, fields, header, announcement bar, footer, dark backgrounds, badges, status colours, images). Most roles have «تلقائي من ألوانك الرئيسية». The full list is in `design.md` §2. The invoice colours are on the invoice page (§4), not here.
- **Contrast check**: only the button pairs (`contrast_button_primary`, `contrast_button_secondary`) and the announcement pair (`contrast_announcement`) are refused below 4.5:1; `invalid_color` means a value is not #RRGGBB. Text and link pairs below 4.5:1 only raise warnings («ألوان تحتاج مراجعة»).
- «تطبيق اللون المقترح / Apply suggested color» (M): fills the field in the screen only; Save applies it.
- «استعادة الألوان الافتراضية / Restore default colors» (M): asks «استعادة ألوان الهوية البصرية الافتراضية؟ احفظ التغييرات بعدها لتطبيقها.» and changes the screen only; nothing is applied until Save.
- [since 3.7.1] Each paid Pro design has «مظهر التصميم / Design appearance» (M). Earlier releases show «شكل «تصميم فائق» / Signature look» only on Signature.
- The theme colour roles and the announcement bar colours are in the same screen. They are set as a pair, or left automatic.

## 4. Invoice — `/{locale}/admin/settings/invoice`

Title «علامة الفاتورة / Invoice branding». Save: «حفظ التغييرات / Save Changes».
- لون الفاتورة الأساسي / Invoice primary colour (#RRGGBB, M)
- لون الفاتورة الثانوي / Invoice secondary colour (#RRGGBB, M)
- [since 3.5.0] No logo field. The screen says «شعار الفاتورة هو شعار المتجر نفسه («أيقونة المتجر» في الإعدادات العامة). إن لم يوجد شعار يظهر اسم المتجر.» / "The invoice logo is the store logo itself (the “Store icon” in General settings). Without a logo the store name is shown." To change the invoice logo, change «أيقونة المتجر» (§1). A logo uploaded here on an older release is no longer used.
- Releases before 3.5.0 only: شعار الفاتورة / Invoice logo (PNG, JPEG or WebP, M); حذف شعار الفاتورة / Remove invoice logo (tick box, R): applied at Save, no confirmation.

## 5. Social links — `/{locale}/admin/settings/social`

Title «التواصل / Social links». [since 3.2.0] Shown with a country picker only when two or more countries are served and the database has the per-country table: «عام / General» (the links for countries without their own contacts), or one country.

**General form** — save «حفظ / Save» (M, all optional, no maximum on this form):
| Panel label | Key | Limit |
|---|---|---|
| واتساب (رقم دولي، مثل 97450000000) / WhatsApp (international number) | `social_whatsapp` | 60 |
| إنستغرام / Instagram | `social_instagram` | 120 |
| فيسبوك / Facebook | `social_facebook` | 255 |
| إكس (تويتر) / X (Twitter) | `social_x` | 120 |
| سناب شات / Snapchat | `social_snapchat` | 120 |
| يوتيوب / YouTube | `social_youtube` | 120 |
| تيك توك / TikTok | `social_tiktok` | 120 |

[since 3.2.0] **Per-country form** — when a country is picked: the same fields for that country, with «حفظ / Save». An empty field is hidden in that country. Its own switch makes the country use its own contacts instead of the general ones.

## 5b. [since 3.5.0] Marketing & verification — `/{locale}/admin/settings/marketing`

Title «التسويق والتحقق / Marketing & verification». It proves to Meta and Google that the store's site belongs to the merchant: the store prints the code as a `<meta>` tag in the head of every storefront page (all designs, Arabic and English, also while closed for maintenance; never in the panel). The page says: «هذه الصفحة تضيف وسم التحقق فقط، ولا تثبّت أي تتبّع أو بكسل أو سكربت.» / "This page only adds the verification tag. It does not install any tracking, pixel or script." No pixel, events or analytics exist in the panel: never tell the merchant this page tracks visits or ads.

Two cards, each with one input, «حفظ الرمز / Save code», the saved code shown under «الرمز المحفوظ / Saved code», and «إزالة الرمز / Remove code» while a code is saved:

| Card | Where the merchant finds the code | Tag name |
|---|---|---|
| «تحقق ميتا (Meta) / Meta verification» | Meta Business settings → Brand safety → Domains → add the domain → meta-tag method | `facebook-domain-verification` |
| «تحقق بحث Google (Search Console) / Google Search verification (Search Console)» | Google Search Console → Add property (URL prefix) → Other verification methods → HTML tag | `google-site-verification` |

- **Save (M).** The merchant gives the code, or the whole tag he copied; the panel keeps only the code (English letters, digits, `-`, `_`; 10 to 100 characters). Paste only what the merchant gave, word for word; never invent, guess or "fix" a code, and never take one from another store or page. A verification code here is public (it is printed in every page), not an authentication secret.
- After a save the card says «تم الحفظ. ارجع الآن إلى Meta Business واضغط «تحقق».» (or Google Search Console): tell the merchant to press Verify there; the agent does not sign in to Meta or Google.
- Refusals (nothing is saved): «هذا وسم تحقق لمزوّد آخر…» (a Google tag in the Meta box or the opposite: paste it in the other card) and «هذا ليس رمز تحقق صالحًا…» (anything else: ask the merchant for the code again). «هذه الصفحة تحتاج تحديث قاعدة البيانات أولًا» means the store needs an update; stop and tell the merchant.
- **Remove (R).** «إزالة الرمز» takes the tag off the storefront at once, with no confirmation; Meta or Google may then mark the site unverified. Only on the merchant's explicit order (§19).
- Check: open the storefront home page source and find the tag (§20 rule 5).

## 6. Allowed countries — `/{locale}/admin/settings/countries`

Title «الدول المسموحة / Allowed countries». Save: «حفظ / Save». Hint: «ابحث عن الدولة واخترها من القائمة. يُحفظ رمز الدولة تلقائياً.»

- **دول المتجر / Store countries** (`store_allowed_countries`, M): search and choose. The Standard plan allows one country. More countries, and markets with their own currency and prices, need the Pro plan. Removing a country with its «×» chip has no confirmation and changes only the list. The server refuses to remove a country that is a market.
- **دول المتجر الرقمي / Digital store countries** (`digital_allowed_countries`, M): shown only while digital products are on. When it is off, the list is kept untouched.

**Markets** — «الأسواق: عملة وأسعار لكل دولة / Markets: currency and prices per country» (M; the main country can be made on any plan, other markets need Pro or a trial). Full detail: `markets.md`. Per market:
- رمز العملة / Currency code (3 letters, required)
- اسم العملة الظاهر / Currency label shown to customers (60 characters)
- مفعلة / Active
- payment flags: تحويل بنكي / Bank transfer, الدفع عند الاستلام / Cash on delivery, بوابة الدفع / Payment gateway, الاستلام من الفرع / Store pickup
- buttons: حفظ / Save, «اجعلها الدولة الرئيسية / Make it the main country» (no confirmation), «اجعلها سوقًا / Make it a market», أعلى / Up, أسفل / Down, **«إيقاف السوق / Stop market»** (a required tick box «أؤكد: تعود الدولة دولة مسموحة بعملة المتجر، وتُحفظ أسعارها وكمياتها وتعود إذا جعلتها سوقًا مجددًا.»; forbidden without an explicit order, see §19)

## 7. Customer sign-up and sign-in — `/{locale}/admin/settings/customer-sign-in`

Title «تسجيل العملاء ودخولهم / Customer sign-up and sign-in». Save: «حفظ / Save» (needs a database update).

- **طريقة التسجيل / Sign-up method** (radio, M):
  - الجوال والبريد / Phone and e-mail (default)
  - الجوال أولاً / Phone first (only when the phone channel works)
  - البريد أولاً / E-mail first (only when the store's e-mail is set up)
- قبول البريد من هذه النطاقات فقط / Accept e-mail only from these domains (switch, M) with النطاقات / Domains (one per line; at most 200 domains, and the text is cut at 8000 characters)
- رفض بريد Microsoft (Outlook وHotmail وLive وMSN) / Refuse Microsoft mail (switch, M)
- Read-only: قنوات إرسال الرموز / Code delivery channels: واتساب / WhatsApp, بريد المتجر / Store mail; «مضبوط / Set up»
- **Test**: رقمك مع رمز الدولة / Your number with the country code, then «إرسال رسالة اختبار / Send test message». This sends a real WhatsApp message. Ask the merchant for the number first.

## 8. Design sections — `/{locale}/admin/settings/design/{section}`

Sections: home, header, footer, product, catalog, cart. Only the super design has groups here. Other designs show «لا توجد إعدادات في هذا القسم لتصميم متجرك الحالي». Each group has its own «حفظ / Save» and is disabled unless the store is on Pro.

- home and header: see `sliders-banners.md` §3 and §4.
- [since 3.3.0] With two or more countries served, home and header have a country picker: header for the offers strip only (§2b), home for the country's own home page (`sliders-banners.md` §3e); footer for the footer details and link columns (§2b).
- catalog: category banners (`sliders-banners.md` §4).
- footer: the footer fields (13 fields plus links). **No copyright field exists: the line is fixed platform text.**
- product, cart: the product page, offer, reviews, product card and cart fields.

Every group and field is listed in `design.md` §3–§6.

## 9. Payments — `/{locale}/admin/payments` (mixed; full detail in `payments.md`)

- **Options** (save «حفظ الخيارات / Save options»):
  - R (they change checkout for customers; SKILL.md rule 3, `payments.md`): تحويل بنكي / Bank transfer, الدفع عند الاستلام / Cash on delivery, الاستلام من المتجر / Store pickup, الدفع الإلكتروني (مفتاح عام لكل المتجر) / Online payment (store-wide switch), كوبونات الخصم / Discount coupons, المحافظ / Wallets ([since 3.5.0] hidden; the wallet way to pay is «التحويل إلى محفظة», `payments.md` §3c), PayPal.
  - العملة / Currency (`currency_name`, M)
  - مزود البوابة / Gateway provider (store-wide mode only, M)
- **Bank** (save «حفظ البنك / Save bank», M): اسم البنك / Bank name, رقم الآيبان / IBAN, هاتف البنك / Bank phone.
- **Gateways per country** (R): «حفظ البوابة / Save gateway», «تشغيل / Activate» (it stops any other gateway in the same country), «إيقاف / Stop», «حذف / Delete» (asks for a tick box «نعم، احذف هذه البوابة وبياناتها»). Credential fields are blank password boxes.
- **Legacy forms** (R), shown only while the per-country gateways are not available on the store's database: the secret fields for Sadad, Stripe (secret key and webhook secret), PayPal (client secret) and MyFatoorah (API key), plus the Stripe public key. A blank secret keeps the stored value; never type or paste a secret. PayPal display addresses (brand, return and cancel URLs) are M.

## 10. AI assistant — `/{locale}/admin/ai-settings` (R)

The API key is restricted and is never shown back. The other fields are described in `ai-and-reports.md` §2; change them only on the merchant's named order.

## 11. Delivery — `/{locale}/admin/delivery` (M)

Cities, areas and fees. Not a settings screen, but the merchant may change them when asked. Full detail: `delivery.md`.

## 12. Licence and updates (R, O)

- `/{locale}/admin/licence` redirects to `/admin/updates`.
- The licence card: reading the plan and state is allowed; «تحديث الحالة / Refresh status» is R (harmless); choosing a plan, checkout, sending a transfer receipt and cancelling a licence order are O. Detail: `staff-licence-security.md` §3.
- [since 3.3.0] The About page also shows the release notes («ملاحظات الإصدار», «ما الجديد في الإصدار X») and the store management skill card (read only; `staff-licence-security.md` §2, §2b).
- «التحقق من التحديثات / Check for updates» (R, harmless: it only reads) and «تحديث الآن / Update now» (O). Update now asks «تأكيد تطبيق التحديث الموقّع على هذا التثبيت؟» and is disabled unless the update is ready.
- Release control (prepare, publish, dev prepare, dev publish) is O; it appears only on the platform's own development install. Publish makes a release available to every active store (each store still presses «تحديث الآن» itself); Promote to Stable is retired and no longer appears. Never press these.

## 13. Account security (O)

`/{locale}/admin/account-security`: profile (e-mail, chat display name, current password, authenticator code), password change, two-factor set-up and disable, and passkeys. **Disabling two-factor has no confirmation dialog (DANGER)**; it needs the current password and the authenticator code, and it signs the admin out. All of it is O: never touch any of these for the merchant. Detail: `staff-licence-security.md` §4.

## 14. Employees (R)

`/{locale}/admin/employees`: create, edit, activate, deactivate and delete staff. Deleting asks «تأكيد حذف الموظف؟». Reading the list is allowed; every change is R, and a password is typed by the merchant. Detail: `staff-licence-security.md` §1.

## 15. Email (R)

`/{locale}/admin/email`: domains, mailboxes with their passwords, sender choice and test send. Reading is allowed; every change is R, and every password is typed by the merchant. Detail: `messaging-and-mail.md` §3.

## 16. Messaging (M, R)

`/{locale}/admin/broadcasts` («مركز الرسائل»; detail in `messaging-and-mail.md`):
- Broadcast form (title and message in either language) pushes to every app user and writes to every customer's inbox, with no confirmation. **Each send is outward-facing: send only when the merchant names the text and asks for the send in that message.**
- WhatsApp code sender (radio): own number or Groupkom Digital's number (M, the merchant's decision).
- The RadKom access key, the OTP key and its «حذف المفتاح» button are R.

## 17. Live chat (M, R, DANGER)

`/{locale}/admin/live-chat`: the switch «تفعيل المحادثة المباشرة / Enable live chat» (M, on by default). **«مسح الكل / Purge all» (R, DANGER) deletes every conversation at once; the text under it says it cannot be undone, but no confirmation is asked.** Never press it without an explicit order (§19). Detail: `messaging-and-mail.md` §4.

## 18. Other screens

- Digital (`/admin/digital`, M): the digital catalogue while the switch is on; only the notice «المنتجات الرقمية متوقفة» while it is off. The switch itself is in §2. Detail: `digital-products.md`.
- Online (`/admin/online`): read only (`orders-and-customers.md` §5).
- Pages (`/admin/pages`, M): delete asks for confirmation.
- Customers (`/admin/customers`): reading is allowed when the task needs it; **changing a customer is forbidden without an explicit order** (`orders-and-customers.md` §4). Delete asks «تأكيد حذف العميل وكل بياناته؟ لا يمكن التراجع.»

## 19. Forbidden without an explicit order

Forbidden unless the merchant gives an explicit order in the same message, naming the action and its target. These are the settings items; the full list for every screen is SKILL.md rule 3.

1. Stopping a market («إيقاف السوق»). It needs its tick box, and **it deletes that country's market row on the server**, so its currency and payment flags are lost (the per-country prices and quantities are kept, as the tick box says).
2. Any change to a customer: changing, deleting, blocking or messaging them (`/admin/customers`, and the customer's own page).
3. Closing the store for maintenance («إغلاق المتجر للصيانة»): no confirmation, and new orders pause.
4. Purging live chat («مسح الكل»): no confirmation, and every conversation is deleted.
5. Disabling two-factor sign-in: no confirmation dialog.
6. Removing the invoice logo (tick box, applied at Save; releases before 3.5.0 only).
7. Removing a store country with its «×» chip. It changes only the list, but the merchant should still decide it.
8. [since 3.2.0] Switching a country's own contacts on or off (`pages-and-contacts.md` §3).
9. [since 3.3.0] Switching a country's own texts (§2b), home page or slider (`sliders-banners.md` §3e) or assistant's store information (`ai-and-reports.md` §2b) on or off, or starting it.
10. [since 3.5.0] Removing a Meta or Google verification code («إزالة الرمز», §5b): no confirmation, and the site may become unverified there.
11. Any action listed as DANGER or outward-facing in another reference (orders, offers, delivery, digital codes, messaging, payments).

## 20. Rules for settings changes

1. Change only the M fields the merchant names, to the values they give. If the request is vague, ask.
2. Change an R item only on the merchant's explicit order, and never an O item. Never type an authentication secret (password, verification code, key, token) or a digital inventory code: ask the merchant to type it in the panel. A coupon code is a public identifier, not a secret; so is a Meta / Google site-verification code (§5b), which the agent pastes only as the merchant gave it.
3. Never do an action from §19 unless the merchant gives an explicit order in that message. Silence, a general request to finish the job, or a similar action on another item is not an order.
4. Confirm the exact value back to the merchant before saving, unless they gave it word for word.
5. After saving, reload the screen and check the value, then check the storefront if the setting shows there.
6. Report every setting you changed, its old and new value, and anything you did not check.
