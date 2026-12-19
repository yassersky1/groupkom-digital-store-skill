# Store design: library, colours, dark mode and the `super` settings

Checked for skill 2.1.0 against the platform source of release 3.3.0, in code, not in a signed-in session. Parts marked with a release exist only from that release on (`SKILL.md` §6). Labels are «Arabic / English». Classes as in `settings-tree.md`: everything here is **M**, changed only when the merchant names the setting and the value, except where marked. The home builder and banners are in `sliders-banners.md`.

Design changes are what every visitor sees. Before saving, tell the merchant what will change; after saving, check the storefront in both languages, on a phone width, in light and dark.

## 1. Where things are

| Screen | Route | Holds |
|---|---|---|
| «الهوية البصرية» (page title «ألوان الواجهة / Storefront colors») | `/{locale}/admin/settings/branding` | design library, colour generator, visitor dark mode, colours, `super` «شكل «تصميم فائق»» |
| «الصفحة الرئيسية / Home page» | `/admin/settings/design/home` | `super` home builder and page options |
| «رأس الصفحة / Header» | `/admin/settings/design/header` | `super` top bar, menu, offers strip |
| «تذييل الصفحة / Footer» | `/admin/settings/design/footer` | `super` footer details and link columns |
| «صفحة المنتج / Product page» | `/admin/settings/design/product` | `super` product display, offer box, reviews, product card |
| «التصنيفات والبحث / Categories and search» | `/admin/settings/design/catalog` | `super` catalogue pages and category banners |
| «السلة وإتمام الطلب / Cart and checkout» (menu «السلة والطلب») | `/admin/settings/design/cart` | `super` cart options |
| General settings | `/admin/settings` | store name, «أيقونة المتجر» (the logo), home sections order, announcement bar, product suggestions |
| Invoice | `/admin/settings/invoice` | invoice colours and logo |

[since 3.3.0] The home, header and footer sections and the announcement bar have a country picker (§4, §7; `settings-tree.md` §2b; `sliders-banners.md` §3e).

The design sections appear in the Settings hub when the active design supports them. [since 3.7.1] This includes all five paid Pro designs. Earlier releases show them for Signature. Opening a section for a design without options shows «لا توجد إعدادات في هذا القسم لتصميم متجرك الحالي.».

**The logo** is «أيقونة المتجر» on General settings. [since 3.2.0] It is also the browser-tab icon. [since 3.5.0] It is also the invoice logo.

The header hint «الشعار نفسه يُرفع من صفحة الهوية البصرية.» is wrong: there is no logo field on the visual identity page.

**Copyright.** No screen has a copyright field. The line «© {year} Groupkom Digital. All rights reserved.» is fixed platform text (O). Only the colour of its bar («شريط الحقوق») can be set.

## 2. Visual identity page — save «حفظ التغييرات»

One main form; nothing reaches the storefront until «حفظ التغييرات». It warns on leaving with unsaved changes.

### 2a. Design library «مكتبة التصاميم» (badge «احترافي»)

[since 3.7.1] Classic, Minimal, Boutique, Bold and Signature are marked «برو فقط / Pro only». All five require active paid Pro and support the advanced controls in §§2f–7. Glass is available on every plan, including trials. Each Pro preset uses its existing palette and saves its own design settings, including country-specific promotion and footer text. Home builder sections and product content stay with the store, including any home list it set up for an individual country.

The plan column below describes earlier releases.

| id | Arabic | English | Plan |
|---|---|---|---|
| glass | زجاجي | Glass | every plan (default) |
| classic | كلاسيكي | Classic | Pro or trial |
| minimal | بسيط | Minimal | Pro or trial |
| boutique | أنيق | Boutique | Pro or trial |
| bold | جريء | Bold | Pro or trial |
| super | تصميم فائق | Signature | **paid Pro only** («برو فقط»), not the trial |

- Picking a card only fills that design's colours into the fields («تم تطبيق ألوان التصميم على الحقول أدناه. احفظ التغييرات لنشره على المتجر.») and resets the optional colour roles to automatic. Save publishes it.
- Switching designs keeps what the merchant saved. Check the effective design before editing an option.
- Locked cards offer «عرض الباقات» (plans: the merchant's step).
- If the plan lapses, the store shows the default design and keeps the saved choice («متجرك يعرض التصميم الافتراضي الآن…»).
- Changing the design is a large visible change: only on the merchant's explicit order naming the design.

### 2b. Smart colour generator «مولّد الألوان الذكي»

Up to five colours («اللون الرئيسي» … «اللون الخامس»), button «ولّد التوزيعة». It fills the fields only («تم اقتراح توزيعة كاملة في الحقول أدناه…»); review, then save. Use the merchant's brand colours as given (hex).

### 2c. Dark mode for visitors «النمط الليلي للزوار»

Switch «السماح للزوار بالنمط الليلي» (default on). On: the store opens in the visitor's device scheme and shows a sun/moon button in the header. Every design supports it. There is no dark mode for the admin panel itself.

### 2d. Colour roles (each #RRGGBB; most have «تلقائي من ألوانك الرئيسية»)

- «الصفحة والأقسام»: «خلفية الصفحة كاملة», «خلفية السلايدر», «خلفية قسم الماركات», «خلفية قسم البطاقات الرقمية» (only while digital is on).
- «النصوص»: «العناوين والنصوص الرئيسية», «النصوص الوصفية», «النصوص الصغيرة».
- «الأزرار»: «لون الزر الرئيسي», «لون الكتابة داخل الزر الرئيسي», «لون الزر الثانوي», «لون الكتابة داخل الزر الثانوي».
- «الروابط والأسعار»: «لون الروابط», «نجوم التقييم».
- «البطاقات والحدود»: «البطاقات واللوحات», «الحدود والفواصل», «الظلال».
- «حقول الإدخال»: «خلفية الحقول», «حدود الحقول», «حلقة التركيز».
- «الشريط العلوي»: «خلفية الشريط العلوي», «نصوص الشريط العلوي».
- «شريط الإعلانات»: «استخدام ألوان الزر الرئيسي», or «خلفية الشريط» and «لون نص الشريط» (set both or neither).
- «أسفل الصفحة»: «خلفية أسفل الصفحة», «نصوص أسفل الصفحة», «روابط أسفل الصفحة», «شريط الحقوق».
- «الخلفيات الداكنة»: text, muted text and links on dark backgrounds.
- «الشارات والأيقونات»: «خلفية شارة العرض», «نص شارة العرض», «الأيقونات», «المفضلة المفعّلة».
- «ألوان الحالة»: «لون الخطأ», «لون النجاح», «لون التنبيه».
- «الصور والمؤثرات»: «خلفية الصور»; «التوهج في التصميم الزجاجي» (Glass only, with «إيقاف التوهج»).

### 2e. Contrast

- Refused below 4.5:1: each button and its label, and the announcement pair. Codes and texts: `contrast_button_primary` «تباين الزر الرئيسي ضعيف (يلزم ≥ 4.5:1)…», `contrast_button_secondary`, `contrast_announcement`; `invalid_color` «ألوان غير صالحة أو تباين الأزرار ضعيف…». «مساعدة التباين» offers «تطبيق اللون المقترح» (black or white).
- Not refused: text or links below 4.5:1 raise «ألوان تحتاج مراجعة» with «استخدام الدرجة المقترحة»; the store shows an adjusted shade. Tell the merchant.
- «استعادة الألوان الافتراضية» asks «استعادة ألوان الهوية البصرية الافتراضية؟ احفظ التغييرات بعدها لتطبيقها.»: it resets the screen to the Glass colours; nothing changes until save. Only on order.

Other errors: `invalid_design`, `design_requires_pro` «مكتبة التصاميم متاحة في الباقة الاحترافية…», `design_requires_pro_plan` ««تصميم فائق» متاح في الباقة الاحترافية المدفوعة فقط…». Success «تم حفظ الإعدادات.».

### 2f. Design appearance (own «حفظ»)

[since 3.7.1] «مظهر التصميم / Design appearance» is available on each paid Pro design. Earlier releases show «شكل «تصميم فائق»» only on Signature.

- «زوايا العناصر»: «حادة», «ناعمة», «دائرية». The default depends on the active design.
- «عرض المحتوى»: «قياسي» (1240 px, default), «عريض» (1440 px).
- «خط العناوين العربية»: «نسخ», «كوفي», «بسيط». The default depends on the active design.
- [since 3.7.2] On Boutique, «تفاصيل أنيق الأصلية / Original Boutique details» is off by default. Turn it on and save to show the card arches and the original footer styling. The store keeps its saved colors, card corner choice, content width, heading font, and footer settings.

## 3. How advanced design groups save

Each group is its own card with the tag «خاص بالتصميم الحالي» and its own «حفظ»; saving one group does not save the others. Success «تم حفظ إعدادات التصميم.». Saving needs the paid Pro plan; otherwise the card says «هذا التصميم يتطلب الباقة الاحترافية المدفوعة، لذلك لا يمكن حفظ إعداداته الآن.» and Save is off. Links accept a store path starting with `/` or a full `https://` address (500 characters).

Errors: `invalid_design_settings` «إحدى القيم غير صالحة. راجع الحقل المحدد ثم احفظ.», `design_settings_unavailable` «تعذر الحفظ لأن قاعدة البيانات لم تُحدَّث بعد.», `design_settings_too_large`, `unknown_design_group`, `design_requires_pro_plan`. Inline checks: «هذا الحقل مطلوب.», «النص أطول من المسموح.», «اكتب مساراً في متجرك يبدأ بـ / أو رابطاً كاملاً يبدأ بـ https://», «تجاوزت العدد المسموح.».

## 4. Header (`/design/header`)

**«الشريط العلوي والشريط الرئيسي»** — switches (all on by default): «إظهار الشريط العلوي», «إظهار رقم الهاتف», «إظهار البريد الإلكتروني», «إظهار اختيار الدولة (عندما يبيع المتجر في أكثر من دولة)», «إظهار زر تغيير اللغة», «إظهار أيقونة البحث», «إظهار أيقونة الحساب», «تثبيت الشريط الرئيسي أعلى الصفحة عند التمرير». The cart icon always shows.
- «رقم الهاتف» (30; digits, spaces, a leading +) and «البريد الإلكتروني» (120). Empty = the store's contact-us WhatsApp and e-mail are shown (`pages-and-contacts.md`); the note under each field says what shows now.
- «ترتيب الشريط الرئيسي»: «الشعار في المنتصف» (default) or «الشعار في البداية».
- «حجم الشعار»: «صغير», «متوسط» (default), «كبير».
- «شعار للخلفيات الداكنة (اختياري)»: PNG (transparent), JPG or WebP up to 9 MB; «رفع صورة», «استبدال الصورة», «إزالة»; saved with the group's «حفظ» («انتظر حتى ينتهي الرفع قبل الحفظ.»).

**«القائمة»** — «مصدر القائمة»: «أقسام المتجر وتصنيفاته» (default) or «قائمة مخصصة» (up to 8 items, each with up to 12 links: «الاسم» 40 in both languages, «الرابط»; «إضافة عنصر», «إضافة رابط تحته»). An item needs a link or at least one link under it. With no valid item the store sections show.

**«شريط العروض»** — see `sliders-banners.md` §4 (it replaces the general announcement bar under `super`).

[since 3.3.0] **Per country** (two or more countries served; mechanics in `settings-tree.md` §2b): a country picker sits at the top. `?country=KW` shows only the card «شريط العروض في {c}» / "Offers strip in {c}" with the line «شريط العروض وحده يمكن أن يختلف لكل دولة. الشريط العلوي والقائمة واحدة في كل الدول؛ عدّلهما من «عام».». The strip's messages and links start empty; its source, motion and seconds start as the general ones. **An own strip set to its own messages with no message is hidden in that country** (the general announcement never shows there in its place); if that country also has its own announcement bar, that one shows.

## 5. Product page (`/design/product`)

- **«عرض المنتج»**: «مكان الصور المصغّرة» («أسفل الصورة» default, «بجانب الصورة»); «عند الضغط على الصورة» («ملء الشاشة» default, «تكبير في مكانها»); «شريط الشراء الثابت» («متوقف», «الهاتف فقط» default, «الكمبيوتر فقط», «الكل»); «طيّ الوصف الطويل خلف «اقرأ المزيد»» (on).
- **«صندوق العرض»** (only on products with an offer): «إظهار صندوق العرض» (off), «نص العرض» (160, one line, both languages), «لون الصندوق» («لون الشارة», «لون الروابط», «لون النجاح», «لون التنبيه»), «ما يُعرض من التوفير» («المبلغ والنسبة», «المبلغ فقط», «النسبة فقط», «بدون»).
- **«مراجعات العملاء المكتوبة»**: «استقبال المراجعات المكتوبة وعرضها في صفحة المنتج» (on); «نشر المراجعات الجديدة»: «بعد موافقتي» (default) or «فوراً». The list «عرض المراجعات» has «نشر», «إخفاء», «حذف» per review: publishing or hiding a customer's review is R; deleting is R and DANGER. Never write a review yourself.
- **«بطاقة المنتج»**: switches «إظهار نسبة الخصم على المنتجات المخفّضة», «إظهار الوسوم الترويجية (مثل «إصدار محدود»)», «إظهار العلامة التجارية», «إظهار التقييم عندما يكون للمنتج تقييمات» (all on); «زر «أضف إلى السلة»» («زر كامل», «أيقونة», «يظهر عند المرور»); «عرض صورة المنتج» («الصورة كاملة» default, «ملء المربع») — `[since 3.5.0]` this choice is gone: product pictures always fill their square edge to edge (cropped from the centre, never stretched), on the card and on the product page; tell the merchant to upload square pictures (1:1) so nothing important is cut; «وسم «جديد» تلقائياً لأحدث المنتجات» (0–48, 0 = off). The promo tags themselves are set on each product's edit page (text 24).

The product edit page also has «الوصف المفصّل» (long description) for Signature and [since 3.7.1] for all five paid Pro designs.

## 6. Catalogue, cart and home options

- **«صفحات التصنيفات والبحث»**: «عدد المنتجات في الصف على الشاشات الكبيرة» («أربعة منتجات» default, «ثلاثة منتجات»); «ما يظهر في شريط التصفية»: «مربع البحث», «الأقسام», «التصنيفات», «الماركات», «المنتجات المميزة فقط» (all on); «إظهار آراء العملاء في صفحات التصنيفات» (off). There is no sort option.
- **«صور التصنيفات»**: see `sliders-banners.md` §4.
- **Cart «السلة وإتمام الطلب»**: «عرض اقتراحات المنتجات في صفحة السلة» (on; suggestions must also be on in General settings «اقتراحات المنتجات»); «تلميح ملاحظة الطلب» (160, one line). Prices, fees, payment methods and order rules do not change here.
- **Home page options**: «المسافة بين الأقسام» and «محاذاة العناوين» (`sliders-banners.md` §3a).
- [since 3.7.1] A multi-country store opens the main country in the home editor and shows only country tabs. Use the separate «تعديل الصفحة المشتركة / Edit the shared home page» action for the blocks inherited by countries without their own home and for the spacing and alignment used across markets. A one-country store has these controls in its usual editor.

## 7. Footer (`/design/footer`)

**«معلومات التذييل»**: «السطر الرئيسي» (80; empty = store name), «نبذة قصيرة» (300), «إظهار أيقونات وسائل التواصل (من صفحة وسائل التواصل)» (on), «روابط تطبيق المتجر» (App Store and Google Play, `https://` only), «طرق الدفع الظاهرة»: «الدفع بالبطاقة», «الدفع عند الاستلام», «التحويل البنكي» (on; a method shows only while it is on in the payment settings), «إظهار Visa», «إظهار Mastercard», «إظهار Apple Pay», «إظهار Google Pay» (off; only while online payment is on), «رقم السجل التجاري» (40; empty hides it). Show only payment marks the store really accepts.

**«أعمدة الروابط»**: up to 4 columns of up to 8 links; each column «عنوان العمود» (40) and «محتوى العمود»: «روابط تكتبها» or «صفحات المتجر». With no column, a column of the store pages shows. [since 3.7.1] The first automatic page column lists every eligible published store page. The limit of eight applies to links entered by hand.

[since 3.3.0] **Per country** (two or more countries served; mechanics in `settings-tree.md` §2b): a country picker sits at the top; `?country=KW` shows the cards «معلومات التذييل في {c}» / "Footer details in {c}" and «أعمدة الروابط في {c}» / "Link columns in {c}", each with its own switch «نص خاص بهذه الدولة» and «حفظ». Text fields (main line, short description, app links, commercial registration number, link columns) start empty; the payment marks and «إظهار أيقونات وسائل التواصل» start as the general ones. An empty main line still shows the store name. The copyright line is not per country (fixed platform text).

## 8. Other designs

Under Glass, use the colours and design picker in §2, General settings (home sections order «واجهة المتجر», announcement bar) and the Sliders screen. On earlier releases this also applied to Classic, Minimal, Boutique and Bold.
