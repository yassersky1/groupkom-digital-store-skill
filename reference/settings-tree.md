# Settings tree

Checked against the code on 2026-11-30 (dev/server). `{locale}` is `ar` or `en`. Labels are the panel's text as «Arabic | English».

Each field and button has a class:

- **M (merchant):** the merchant may change it, but only when they name that setting and that change in the message. Confirm the exact value before saving.
- **R (restricted):** never change it through this skill. Secrets, credentials, licence and plan, updates, staff, two-factor and passkeys, mailbox passwords, and the OTP key.
- **O (owner only):** never change it. The copyright line is fixed platform text, and release promote and publish belong to the platform owner.

Before any setting change, check §19: some actions are forbidden without an explicit order, and some act at once and cannot be undone.

## 1. The hub

Sidebar: «الإعدادات / Settings» → `/{locale}/admin/settings`. The hub (`أقسام الإعدادات / Settings sections`) links to:

- إعدادات عامة / General → `/admin/settings`
- الهوية البصرية / Visual identity → `/admin/settings/branding` (its page title is «ألوان الواجهة / Storefront colors»)
- one entry per design section, only for sections the active design uses (§4)
- فاتورة المتجر / Invoice branding → `/admin/settings/invoice`
- التواصل / Social → `/admin/settings/social`
- الدول / Countries → `/admin/settings/countries`
- تسجيل العملاء / Customer sign-up → `/admin/settings/customer-sign-in`
- البريد الإلكتروني / Email → `/admin/email` (R)
- إعدادات الدفع / Payments → `/admin/payments` (R, mixed; §3)
- الذكاء الاصطناعي / AI settings → `/admin/ai-settings` (R, only with the AI feature)

Old bookmarks `#settings-invoice`, `#settings-countries`, `#settings-social` and `#settings-branding` redirect to the new routes. `/admin/settings/selling-countries` redirects to `/admin/settings/countries`.

## 2. Store settings — `/{locale}/admin/settings`

Title: إعدادات المتجر / Store settings.

**Maintenance card**
- Shows the store status.
- «إغلاق المتجر للصيانة / Close store for maintenance» (M, **DANGER**): no confirmation. Visitors see a maintenance page, and new orders stop. The admin stays available. Only when the merchant asks for it in those words.
- «إعادة فتح المتجر / Reopen store» (M).

**Digital products**
- «بيع المنتجات الرقمية (الأكواد والبطاقات الرقمية) / Sell digital products (codes and digital cards)» (M): one switch, default on. Switching it off hides digital products in the whole store, and nothing is deleted. Save button: حفظ.

**General form** — button «حفظ التغييرات / Save Changes»
| Panel label | Key | Class | Required |
|---|---|---|---|
| اسم المتجر (عربي) / Store name (Arabic) | `site_name_ar` | M | yes |
| اسم المتجر (إنجليزي) / Store name (English) | `site_name_en` | M | yes |
| أيقونة المتجر / Store icon | `site_icon` | M | no (image file) |
| المنطقة الزمنية للمتجر / Store time zone | `store_timezone` | M | yes (default Asia/Riyadh; needs a database update) |

**Home sections order** — «ترتيب أقسام الصفحة الرئيسية / Home sections order» (M): drag, or «تحريك لأعلى / Move up» and «تحريك لأسفل / Move down». Each row has a «ظاهر / Published» switch: العلامات / Brands, العروض / Offers, المميزة / Featured, الأحدث / Latest, أقسام المتجر / Store sections. The digital row is fixed and links to the digital card.

**Announcement bar** — «شريط الأخبار / Announcement bar» (M)
- إظهار شريط الأخبار / Show the announcement bar (switch). Turning it on needs text.
- النص بالعربية / Arabic text (200 characters)
- النص بالإنجليزية / English text (200 characters)
- رابط (اختياري) / Link (optional): a site path or an http(s) address, up to 500 characters
- سرعة حركة شريط الأخبار / Announcement speed: 20 to 160 px per second, default 60; presets بطيئة / Slow, عادية / Normal, سريعة / Fast
- The bar's colours are set on the visual identity page. Under the super design, the offers strip replaces this bar (`sliders-banners.md` §4).

**Product suggestions** — «اقتراحات المنتجات / Product suggestions» (M), save «حفظ الاقتراحات / Save suggestions» (needs a database update):
- «عملاء اشتروا أيضاً» في صفحة المنتج / "Customers also bought" on the product page
- «بدائل متوفرة» عند نفاد المنتج / "Available alternatives" when sold out
- اقتراحات في صفحة السلة / Suggestions on the cart page

## 3. Visual identity — `/{locale}/admin/settings/branding`

Page title «ألوان الواجهة / Storefront colors». Save: «حفظ التغييرات / Save Changes».

- **Design library** (radio `storefront_design`, M): the designs. Plans lock some choices; the strict-Pro design needs an active Pro licence (a trial does not count). A locked choice links to the licence page (R).
- **Dark mode** switch (M).
- **Colours** (M), each as #RRGGBB and optional:
  - backgrounds: top bar, footer, slider, brands section, whole page, digital cards section, features section;
  - text: headings and main text, description text, small text;
  - buttons: primary and its label, secondary and its label;
  - links: link colour;
  - invoice: primary and secondary colour (the same two fields as §4).
- **Contrast check**: a text and background pair below 4.5:1 is refused with «invalid_color». Fix the colour the panel names.
- «تطبيق اللون المقترح / Apply suggested color» (M): fills the field in the screen only; Save applies it.
- «استعادة الألوان الافتراضية / Restore default colors» (M): asks «استعادة ألوان الهوية البصرية الافتراضية؟» and changes the screen only; nothing is applied until Save.
- Super design only: group «شكل «تصميم فائق» / Signature look» (M, Pro).
- The theme colour roles and the announcement bar colours are in the same screen. They are set as a pair, or left automatic.

## 4. Invoice — `/{locale}/admin/settings/invoice`

Title «علامة الفاتورة / Invoice branding». Save: «حفظ التغييرات / Save Changes».
- لون الفاتورة الأساسي / Invoice primary colour (#RRGGBB, M)
- لون الفاتورة الثانوي / Invoice secondary colour (#RRGGBB, M)
- شعار الفاتورة / Invoice logo (PNG, JPEG or WebP, M)
- حذف شعار الفاتورة / Remove invoice logo (tick box, M): applied at Save, no confirmation.

## 5. Social links — `/{locale}/admin/settings/social`

Title «التواصل / Social». Shown with a country picker only when two or more countries are served: «عام / General» (the links for countries without their own contacts), or one country.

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

**Per-country form** — when a country is picked: the same fields for that country, with «حفظ / Save». An empty field is hidden in that country. Its own switch makes the country use its own contacts instead of the general ones.

## 6. Allowed countries — `/{locale}/admin/settings/countries`

Title «الدول المسموحة / Allowed countries». Save: «حفظ / Save». Hint: «ابحث عن الدولة واخترها من القائمة. يُحفظ رمز الدولة تلقائياً.»

- **دول المتجر / Store countries** (`store_allowed_countries`, M): search and choose. The Standard plan allows one country. More countries, and markets with their own currency and prices, need the Pro plan. Removing a country with its «×» chip has no confirmation and changes only the list. The server refuses to remove a country that is a market.
- **دول المتجر الرقمي / Digital store countries** (`digital_allowed_countries`, M): shown only while digital products are on. When it is off, the list is kept untouched.

**Markets** — «الأسواق: عملة وأسعار لكل دولة / Markets: currency and prices per country» (M, Pro only). Per market:
- رمز العملة / Currency code (3 letters, required)
- اسم العملة الظاهر / Currency label shown to customers (60 characters)
- مفعلة / Active
- payment flags: تحويل بنكي / Bank transfer, الدفع عند الاستلام / Cash on delivery, بوابة الدفع / Payment gateway, الاستلام من الفرع / Store pickup
- buttons: حفظ / Save, «اجعلها الدولة الرئيسية / Make it the main country», «اجعلها سوقًا / Make it a market», أعلى / Up, أسفل / Down, **«إيقاف السوق / Stop market» (forbidden for this skill, see §19)**

## 7. Customer sign-up and sign-in — `/{locale}/admin/settings/customer-sign-in`

Title «تسجيل العملاء ودخولهم / Customer sign-up and sign-in». Save: «حفظ / Save» (needs a database update).

- **طريقة التسجيل / Sign-up method** (radio, M):
  - الجوال والبريد / Phone and e-mail (default)
  - الجوال أولاً / Phone first (only when the phone channel works)
  - البريد أولاً / E-mail first (only when the store's e-mail is set up)
- قبول البريد من هذه النطاقات فقط / Accept e-mail only from these domains (switch, M) with النطاقات / Domains (one per line, up to 8000 characters)
- رفض بريد Microsoft (Outlook وHotmail وLive وMSN) / Refuse Microsoft mail (switch, M)
- Read-only: قنوات إرسال الرموز / Code delivery channels: واتساب / WhatsApp, بريد المتجر / Store mail; «مضبوط / Set up»
- **Test**: رقمك مع رمز الدولة / Your number with the country code, then «إرسال رسالة اختبار / Send test message». This sends a real WhatsApp message. Ask the merchant for the number first.

## 8. Design sections — `/{locale}/admin/settings/design/{section}`

Sections: home, header, footer, product, catalog, cart. Only the super design has groups here. Other designs show «لا توجد إعدادات في هذا القسم لتصميم متجرك الحالي». Each group has its own «حفظ / Save» and is disabled unless the store is on Pro.

- home and header: see `sliders-banners.md` §3 and §4.
- catalog: category banners (`sliders-banners.md` §4).
- footer: the footer fields (13 fields plus links). **No copyright field exists: the line is fixed platform text.**
- product, cart: the product page, offer, reviews, product card and cart fields.

Field labels for these groups are in the design code, not in this reference. For any field not listed here, ask the merchant and check the panel before saving.

## 9. Payments — `/{locale}/admin/payments` (R, mixed)

- **Options** (save «حفظ الخيارات / Save options»):
  - M, but these change checkout for customers, so change them only when the merchant names the method: تحويل بنكي / Bank transfer, الدفع عند الاستلام / Cash on delivery, الاستلام من المتجر / Store pickup, الدفع الإلكتروني (مفتاح عام لكل المتجر) / Online payment (store-wide switch), كوبونات الخصم / Discount coupons, المحافظ / Wallets, PayPal.
  - العملة / Currency (`currency_name`, M)
  - مزود البوابة / Gateway provider (store-wide mode only, M)
- **Bank** (save «حفظ البنك / Save bank», M): اسم البنك / Bank name, رقم الآيبان / IBAN, هاتف البنك / Bank phone.
- **Gateways per country** (R): «حفظ البوابة / Save gateway», «تشغيل / Activate» (it stops any other gateway in the same country), «إيقاف / Stop», «حذف / Delete» (asks for a tick box «نعم، احذف هذه البوابة وبياناتها»). Credential fields are blank password boxes.
- **Legacy forms** (R): the secret fields for Sadad, Stripe (secret key and webhook secret), PayPal (client secret) and MyFatoorah (API key), plus the Stripe public key. A blank secret keeps the stored value; never type or paste a secret. PayPal display addresses (brand, return and cancel URLs) are M.

## 10. AI assistant — `/{locale}/admin/ai-settings` (R)

The API key is restricted and is never shown back. Other fields on this page are not covered by this reference: do not change them.

## 11. Delivery — `/{locale}/admin/delivery` (M)

Cities, areas and fees. Not a settings screen, but the merchant may change them when asked.

## 12. Licence and updates (R, O)

- `/{locale}/admin/licence` redirects to `/admin/updates`.
- The licence card (plan, order, transfer, refresh) is R.
- «تحقق من التحديثات / Check updates» and «تحديث الآن / Update now» are R. Update now asks «تأكيد تطبيق التحديث الموقّع على هذا التثبيت؟» and is disabled unless the update is ready.
- Release control (prepare, publish, promote, dev prepare, dev publish) is O. Promote asks «اختبرت هذا الإصدار على كاردكوم وأوافق على إتاحته لجميع التثبيتات المستقرة المؤهلة». Never press these.

## 13. Account security (R)

`/{locale}/admin/account-security`: profile (e-mail, chat display name, current password, authenticator code), password change, two-factor set-up and disable, and passkeys. **Disabling two-factor has no confirmation (DANGER).** Never touch any of these for the merchant.

## 14. Employees (R)

`/{locale}/admin/employees`: create, edit, activate, deactivate and delete staff. Deleting asks «تأكيد حذف الموظف؟». Never change staff accounts through this skill.

## 15. Email (R)

`/{locale}/admin/email`: domains, mailboxes with their passwords, sender choice and test send. Never change them through this skill.

## 16. Messaging (M, R)

`/{locale}/admin/broadcasts`:
- Broadcast form (title and message in both languages) sends to customers. **Each send is outward-facing: send only when the merchant names the text and asks for the send in that message.**
- WhatsApp code sender (radio): own number or Groupkom Digital's number (M, owner's decision).
- The WhatsApp key and its «إزالة» button are R.

## 17. Live chat (M, DANGER)

`/{locale}/admin/live-chat`: the switch «تفعيل المحادثة المباشرة / Enable live chat» (M, on by default). **«مسح الكل / Purge all» deletes every conversation at once; the text under it says it cannot be undone, but no confirmation is asked.** Never press it through this skill.

## 18. Other screens

- Digital (`/admin/digital`, M): shows the switch's notice; the switch itself is in §2.
- Online (`/admin/online`): read only.
- Pages (`/admin/pages`, M): delete asks for confirmation.
- Customers (`/admin/customers`): **forbidden for this skill.** Never open to change, delete, block or message a customer. Delete asks «تأكيد حذف العميل وكل بياناته؟ لا يمكن التراجع.»

## 19. Forbidden without an explicit order

Forbidden unless the merchant gives an explicit order in the same message, naming the action and its target:

1. Stopping a market («إيقاف السوق»). **Stop market also deletes that country's market row on the server**, so its currency and payment flags are lost, although the screen says the prices are kept. Never stop a market through this skill.
2. Any change to a customer: changing, deleting, blocking or messaging them (`/admin/customers`, and the customer's own page).
3. Closing the store for maintenance («إغلاق المتجر للصيانة»): no confirmation, and new orders pause.
4. Purging live chat («مسح الكل»): no confirmation, and every conversation is deleted.
5. Disabling two-factor sign-in: no confirmation.
6. Removing the invoice logo (tick box, applied at Save).
7. Removing a store country with its «×» chip. It changes only the list, but the merchant should still decide it.

## 20. Rules for settings changes

1. Change only the M fields the merchant names, to the values they give. If the request is vague, ask.
2. Never change an R or an O item, and never type a secret, a password or a code. Ask the merchant to do it in the panel.
3. Never do an action from §19 unless the merchant gives an explicit order in that message. Silence, a general request to finish the job, or a similar action on another item is not an order.
4. Confirm the exact value back to the merchant before saving, unless they gave it word for word.
5. After saving, reload the screen and check the value, then check the storefront if the setting shows there.
6. Report every setting you changed, its old and new value, and anything you did not check.
