# Sliders and banners

Checked for skill 2.1.0 against the platform source of release 3.3.0, in code, not in a signed-in session. Parts marked with a release exist only from that release on (`SKILL.md` §6). `{locale}` is `ar` or `en`. Labels are the panel's text as «Arabic | English». In §2 «Required» means the panel or server refuses the save without it; in §3 (super blocks) «needed» means the block is not shown on the storefront while the field is empty (the save is not refused). The slider designer is on by default; if the panel shows the older form instead, follow §2b.

Two kinds of picture appear on the home page:

- **Home slider** (`السلايدر | Sliders`, sidebar group Content): the rotating slides at the top of the home page. Managed on `/{locale}/admin/sliders`.
- **Banners**: blocks of the home page built in the super design (`/{locale}/admin/settings/design/home`), plus a few banner strips in the design settings (§4). Only the super design has them.

## 1. Where things are

- Sidebar: Content («المحتوى») → Sliders. The Sliders screen has tabs «Pages» and «Sliders».
- `/{locale}/admin/sliders`: list. Button «سلايد جديد | New slider».
- `/{locale}/admin/sliders/new`: opens the designer.
- `/{locale}/admin/sliders/{id}`: opens the designer, or the legacy form if the designer is off.
- `/{locale}/admin/sliders/{id}/design`: the designer for an existing slide.
- [since 3.3.0] With two or more countries served, `?country=KW` on any of these works on that country's own slides (§3e).

## 2. Home slider, designer (default)

### 2a. The designer

Title «مصمم السلايدر | Slider designer»; a new slide is titled «شريحة جديدة | New slide». Three tabs: «العنصر | Element», «الشريحة | Slide», «الإطار والمقاس | Frame & size».

**Slide tab** — «بيانات الشريحة | Slide details»:

| Panel label | Required | Limits and rules |
|---|---|---|
| العنوان بالعربية / Title (Arabic) | no | 200 characters |
| العنوان بالإنجليزية / Title (English) | no | 200 characters |
| الترتيب / Order | no | whole number; the panel clamps to −9999…9999 |
| منشورة في المتجر / Published in the store | no | tick box |
| صورة الشريحة / الغلاف / Slide image / poster | **yes, or the video** | JPEG, PNG or WebP; 10 MB |
| فيديو الشريحة (صامت دائمًا) / Slide video (always muted) | **yes, or the image** | MP4 or MOV; up to 60 s and 30 MB; the sound is removed and the file converted to H.264 automatically |
| طريقة الملء — كمبيوتر/جوال / Fit — Desktop/Mobile | no | «تغطية (قص) / Cover (crop)» or «احتواء كامل / Contain (whole)», set separately for each size; this is how the picture is cropped for the phone |
| نقطة التركيز X/Y / Focal point | no | 0 to 100 |
| طبقة تعتيم / Dim overlay, قوة التعتيم % / Overlay strength % | no | strength 0 to 90 |
| لون خلفية الشريحة / Slide background colour | no | |
| رابط الشريحة كاملة / Whole-slide link | no | up to 500; a site path such as `/ar/offers` or an `https://` address; an invalid link is saved empty without a warning |
| وصف الشريحة بالعربية / بالإنجليزية / Slide description (Arabic / English) | no | 200 characters each (used for screen readers) |

The slide needs a background image or a video before it can be saved («أضف صورة خلفية أو فيديو للشريحة»).

**Frame & size tab** — «هذه الإعدادات مشتركة لكل شرائح السلايدر»: these apply to every slide of the slider.

| Panel label | Values |
|---|---|
| طريقة المقاس / Sizing | «نسبة أبعاد / Aspect ratio» (default) or «ارتفاع ثابت / Fixed height» |
| Desktop ratio | 8:3 (default), 16:9, 21:9, 3:1, 4:3, 1:1, custom (width and height 1 to 32) |
| Mobile ratio | 4:5 (default), 1:1, 3:4, 9:16, 16:9 |
| Height | desktop 120 to 1200 px; mobile 120 to 1000 px |
| Margins top, bottom, side | 0 to 200 |
| عرض السلايدر / Slider width | full, page, or custom (480 to 2560 px) |
| استدارة الإطار (px) / Frame radius | 0 to 48 |
| مدة الشريحة (ثانية) / Slide duration | 2 to 15 seconds |
| الانتقال / Transition | «انزلاق / Slide» or «تلاشي / Fade» |
| Arrows, Dots, «إيقاف مؤقت عند المرور بالماوس / Pause on hover» | tick boxes |
| «إعادة الإطار الافتراضي (8:3) / Reset to the default frame (8:3)» | button |

**Element tab** — add text, buttons and pictures on top of the slide:

- Toolbar: «＋ نص / Text», «＋ زر / Button», «＋ صورة / Image». At most 16 elements.
- Order: «للأمام / Forward», «للخلف / Backward»; «تكرار / Duplicate»; «حذف / Delete» (**DANGER**: no confirmation is asked).
- Per element: text in Arabic and English (the server cuts text at 300 characters without warning); link (500 characters, for buttons and pictures); alt text (200); position in percent (left, top, width); font size; weight; alignment; line height; colour and background; padding and radius; shadow; opacity; entrance animation (none, fade, up, down, zoom) and its delay; «إخفاء في هذا المقاس / Hide on this size».
- «انسخ مواضع الكمبيوتر إلى الجوال / Copy desktop positions to mobile» copies desktop positions to the phone size.

**Toolbar and save**: «الكمبيوتر / Desktop» and «الجوال / Mobile» switch the preview; «معاينة المتجر / Preview store» opens the storefront in a new tab; undo and redo; «خطوط المحاذاة / Alignment guides».
Save: «حفظ التصميم / Save design» (enabled only after a change). Messages: «تم حفظ التصميم.», «تم إنشاء الشريحة.», «تغييرات غير محفوظة».

[since 3.3.0] «يجري الآن تعديل آخر على الشرائح. انتظر لحظة ثم احفظ مرة أخرى.» means another slide change is running: wait, then save again.

### 2b. The older form (only when the designer is off or its storage is missing)

Fields: العنوان (عربي) / Title (Arabic), العنوان (إنجليزي) / Title (English) (both optional, no limit in the panel; the database stores 200); «خلفية النص / Behind the text» (none, dark plate, or the old dark plate for slides saved before the feature); «لون النص / Text colour» (empty = white); الصورة / Image (required on a new slide; on edit an empty image keeps the old one; recommended 8:3 at 1920 × 720); الترتيب / Sort order (number, default 0); نشط / Active (ON by default).
Buttons: حفظ / Save, رجوع / Back, حذف / Delete (asks «تأكيد الحذف؟ لا يمكن التراجع.»).
On the list: «تعديل السلايد / Edit slider», «إخفاء / Hide» or «نشر / Publish», «حذف».
The «خلفية النص» and «لون النص» fields need a database update; without it they are not shown.

## 3. Banners in the advanced home builder

Open `/{locale}/admin/settings/design/home` (titled «الصفحة الرئيسية / Home page»). **Writing needs the paid Pro plan**. See the builder’s design availability below.

### 3a. The builder

[since 3.7.1] The builder and its country tabs work in all five paid Pro designs. Earlier releases require Signature.

Title «أقسام الصفحة الرئيسية / Home page blocks». Once the builder has been saved, the General settings section order («واجهة المتجر») no longer changes the advanced home page. A digital block shows «لا يظهر: المنتجات الرقمية متوقفة» while digital products are off. In the shared editor, below the builder, two page options: «المسافة بين الأقسام / Space between blocks» (متقاربة, عادية (default), واسعة) and «محاذاة العناوين / Title alignment» (في الوسط (default), في بداية السطر).

- «إضافة قسم / Add a block»: choose a type in the list, then «إضافة / Add». The page holds up to 40 blocks, and each type has its own maximum (below).
- Per block: «نقل لأعلى / Move up», «نقل لأسفل / Move down», «إخفاء / Hide» or «إظهار / Show», «تعديل / Edit» or «تم / Done», «نسخ / Duplicate», «حذف / Delete» (**DANGER**: asks first).
- Delete asks: «حذف هذا القسم من الصفحة؟» with «نعم، احذفه / Yes, delete it» and «إلغاء / Cancel».
- Status labels on blocks: «مخفي / Hidden», «ظاهر / Shown», «يبدأ لاحقاً / Starts later», «انتهى / Ended», «جديد / New».
- Save bar: «حفظ / Save», «كل التغييرات محفوظة / All changes saved», «توجد تغييرات غير محفوظة / Unsaved changes». Nothing reaches the storefront before Save.

### 3b. Block types and their maximum per page

| Block (AR / EN) | Max per page | What it holds |
|---|---|---|
| بانر عريض / Wide banner | 6 | one picture or video, optional title and second line |
| شرائح العروض / Offer slider | 2 | up to 8 slides with title, subtitle, button and time window |
| بانران متجاوران / Two banners side by side | 4 | two pictures with captions |
| منتج مع بانر / Product with banner | 6 | one product, a picture and a title |
| عدّاد تنازلي / Countdown | 3 | title, text, button, end time |
| تسوق حسب التصنيف / Shop by category | 3 | up to 8 category tiles |
| دوائر الصور / Image circles | 4 | up to 16 pictures with a name and link |
| القصص / Stories | 2 | up to 20 stories, each a cover with an optional video («الغلاف والفيديو»), a story title (60) and an optional linked product; a picture story shows 3 to 15 seconds |
| شرائح العرض / Slideshow | 1 | shows the slides of the Sliders screen (§2); `[since 3.5.0]` it spans the whole screen width: side margin 0 = touching the screen edges, «page» width = the width of the other blocks |
| brands, digital products, featured products, latest products, offers, store sections | 1 each | lists; no pictures to enter |
| product carousel 12, testimonials 3, FAQ 3, features 4 | as shown | text and lists |

### 3c. Wide banner (the one to use for a plain picture)

| Panel label | Required | Rules |
|---|---|---|
| الصورة أو الفيديو / Image or video | **needed** (the banner is hidden without it) | JPG, PNG or WebP up to 10 MB; or an MP4 up to 30 MB as a video |
| صورة الجوال (اختيارية) / Mobile image (optional) | no | locked until a desktop picture or video exists; removing the desktop picture removes the phone one too |
| فيديو (اختياري) / Video (optional) | no | MP4 |
| وصف الصورة بالعربية / English description | no | 160 characters |
| الرابط (اختياري) / Link (optional) | no | where the banner leads; see the `[since 3.6.0]` catalogue-link rule below |
| عرض البانر في الصفحة / Width on the page | default «بعرض الشاشة / Full width» | or «بعرض المحتوى / Content width» |
| مقاس الكمبيوتر / Computer size | default 1440 × 371 | each number 100 to 4000 px; ratio between 1:1 and 10:1 |
| مقاس الجوال / Phone size | default 750 × 563 | each number 100 to 4000 px; ratio between 1:2 and 6:1 |
| العنوان على البانر / Title on the banner | no | 60 characters per language |
| سطر ثانٍ تحت العنوان (اختياري) / Second line (optional) | no | 120 characters per language |
| مكان النص بالعرض / Text position across | start (default), center, end | |
| مكان النص بالارتفاع / Text position up and down | top, middle (default), bottom | |
| حجم العنوان / Title size, حجم السطر الثاني / Second-line size | small, medium (default), large, xlarge | |
| لون النص / Text colour | empty = theme colour | |
| [since 3.5.0] لا يتوقف الفيديو عند لمس الشاشة / Do not pause the video when the screen is touched | off (default) | only for a video banner. No play or pause button is ever shown on the video. With a link, a touch opens the link. Without a link: off = a touch pauses and plays again; on = a touch changes nothing |

Input over a length or count limit is refused with the field named; nothing is cut.

[since 3.5.0] A banner with a link opens it when tapped even without a description; before 3.5.0 a wide banner or a two-banner tile with a link but no «وصف الصورة» (and, for the wide banner, no title or second line) did not open its link, so on an older store fill the description. The link is a store path starting with `/` (e.g. `/ar/offers`) or an `https://` address; anything else is refused. [since 3.5.0] A link to the store's own address (its full `https://` address, or a path) opens in the same tab; a link to another site opens in a new tab. A store path is still the simplest choice.

[since 3.6.0] **Catalogue links follow the visitor's language.** On the home page's blocks that carry a link (wide banner, two banners, image circles, product with banner, offer slider, countdown, stories, and the product carousel's own «عرض المزيد» link; only where the block actually renders a link: a picture banner in «منتج مع بانر / Product with banner» needs button text or an image description, a countdown needs button text, a wide banner or two-banner tile needs the link itself), a link to the store's catalogue (`/ar/catalog…`, `/en/catalog…`, a bare `/catalog…`, or the store's own full `https://` address ending in `/catalog…`) opens the catalogue in the language the visitor is browsing, keeping the section or filter (`?section_id=13`) and the `#` part exactly as saved. So save ONE link, e.g. `/ar/catalog?section_id=13`; never add a second link per language. A trailing slash (`/ar/catalog/`) is the same catalogue; a deeper path (`/ar/catalog/x`), a look-alike (`/ar/catalogue`) and a language the store does not have (`/fr/catalog`) are left as saved. Links to any other page (e.g. `/ar/offers`, `/en/brands`) and links to other sites open exactly as saved, so for those choose the path of the page deliberately. Before 3.6.0 the saved language prefix is opened as it is: the English page then opens the Arabic catalogue, so on an older store save the link in the language of the page, or ask the merchant to update. This does not apply to the Sliders screen's «رابط الشريحة كاملة / Whole-slide link» (§2): it opens exactly as saved.

### 3d. Other block fields worth knowing

- **Product with banner**: product (needed), picture or video (needed), format large (default) or small, side start or end, title (80), button text (30), a panel or no panel behind the title, text colour.
- **Offer slider**: per slide: picture (a slide with neither picture nor video is skipped), phone video (optional), title (80), subtitle (160), button (30), «تظهر من / Shows from» and «تظهر حتى / Shows until». Block: autoplay 0 to 20 seconds (default 6), standard or tall height, text position, panel, veil or none behind the text, text colour.
- **Countdown**: title (80), text (240), button (30), link, background picture and phone background picture (optional), «ينتهي في / Ends at», after the end: hide (default) or show a message (160).
- **Two banners**: first picture (needed), its caption (60), second picture, its caption (60). [since 3.5.0] «مقاس كل بانر على الكمبيوتر / Size of each banner on a computer» and «مقاس كل بانر على الجوال / Size of each banner on a phone» (default 653 × 494; each number 100 to 4000 px; computer ratio 1:2 to 4:1, phone ratio 1:2 to 2.5:1): the picture's width and height; each banner always takes half the row and this shape, so the two stay side by side on phones too and never run off the screen. Before 3.5.0 the two banners stack on phones and have no size fields.
- **Category tiles**: title (80); up to 8 tiles, each a category, an optional picture and an optional other name (40).
- **Image circles**: title (80); size large or small; up to 16 items with a picture, a name (40) and a link.
- **Stories**: title (80); «مدة القصة المصوّرة» 3 to 15 seconds (default 6) for picture stories; up to 20 items, each a cover and video, a title (60) and a linked product.

### 3e. [since 3.3.0] Home page and slider per country (stores serving two or more countries)

Before 3.3.0 the home page and the slider are general only: the same in every country, with no picker.

The Pro home builder (`/{locale}/admin/settings/design/home`) and the slider (`/{locale}/admin/sliders`) each have a country picker «الدولة / Country»: «عام / General» plus each served country (main marked «الرئيسية»). Shown only while two or more countries are served and the database has the update (otherwise «الصفحة الرئيسية الخاصة بكل دولة تحتاج تحديث قاعدة البيانات. تعمل الصفحة العامة كالمعتاد.»). «عام» is today's page with the line ««عام»: الصفحة الرئيسية التي تظهر في كل دولة لم تُفعَّل لها صفحة خاصة.» (builder) or ««عام»: الشرائح التي تظهر في كل دولة لم تُفعَّل لها شرائح خاصة.» (slider).

[since 3.7.1] In all five paid Pro designs, a multi-country store shows only the served-country tabs and opens the main country by default. Select a country to edit its page. To edit the shared home, open «تعديل الصفحة المشتركة / Edit the shared home page». Its blocks are inherited only by countries without an active own page. Its spacing and title alignment apply across markets. A single-country store opens its usual home builder. The Slider page keeps its own picker, including «عام». If the home editor cannot load the served countries, retry after the notice.

Two parts, two switches: the builder's blocks and the slider's slides. A country may have its own slides and the general blocks, or the reverse. The builder's «شرائح العرض» block shows the slider, so a country's builder card says «قسم «شرائح العرض» في هذه الصفحة يعرض شرائح صفحة «السلايدر». لتكون شرائح {c} خاصة بها فعّل ذلك من صفحة «السلايدر».» with the link «شرائح السلايدر لهذه الدولة».

**Rules.** A country shows the general home until its own is switched on; switched on, it shows only its own list. **An empty own list shows nothing**: no block (the `super` home shows its empty-store notice) or no slide (no slider). Switching off keeps the country's list for later. Later changes to the general home never reach a country that has started its own. Product blocks still follow each country's prices and stock. Block spacing and title alignment stay general. The mobile app and the older storefront pages show the main country's home.

**Card** «الصفحة الرئيسية في {c}» / "Home page in {c}" or «شرائح السلايدر في {c}» / "Slider slides in {c}", with a status line («يرى المتسوّق في {c} الآن الصفحة الرئيسية العامة للمتجر.» / «يرى المتسوّق في {c} الأقسام المرتّبة هنا فقط.»; for slides «يرى المتسوّق في {c} الآن شرائح السلايدر العامة.» / «يرى المتسوّق في {c} الشرائح المنشورة هنا فقط.»).

1. **Start (once per country).** Before the first start the card offers two buttons instead of the switch; each saves at once:
   - «ابدأ من نسخة من الصفحة العامة (N أقسام)» / "Start from a copy of the general home (N blocks)", or for slides «ابدأ من نسخة من الشرائح العامة (N شرائح)» / "Start from a copy of the general slides (N slides)": a real copy of the blocks (order, pictures, dates) or of every slide (active or hidden, with its design, texts, links and pictures, and the slider frame);
   - «ابدأ فارغة» / "Start empty": no blocks or no slides (the slider frame starts as the general one).
   - **Starting does not switch the country on**: «البدء لا يغيّر ما يراه المتسوّق في {c}: يبقى يرى الصفحة العامة حتى تفعّل «خاصة بهذه الدولة» وتحفظ. يمكنك تجهيزها أولًا.» Notice «جاهزة للتعديل. فعّل «خاصة بهذه الدولة» عندما تريد إظهارها.». A start is accepted only once (a second one is refused: «لهذه الدولة صفحة خاصة بالفعل.»); there is no reset to a fresh copy.
2. **Edit.** Once started, the card shows how it started («بدأت من نسخة من الصفحة العامة.» or «بدأت فارغة.»), «التعديلات اللاحقة على الصفحة العامة لا تنتقل إلى {c}.», and below it the same builder («أقسام الصفحة الرئيسية في {c}») or the slide table («شرائح {c}») working on that country's list only. New, edit, designer and caption forms carry `?country=KW`; the designer saves that country's slides and frame. Limits and picture rules are the general ones (§3, §7). While off: «أقسام {c} أدناه محفوظة ولا تظهر حتى تفعّل «خاصة بهذه الدولة».».
3. **Switch** «خاصة بهذه الدولة» / "Own for this country" + «حفظ»; notice «تم الحفظ لهذه الدولة.». On with an empty list: «صفحة {c} الخاصة فارغة: لن يظهر فيها أي قسم حتى تضيف أقسامًا.» / «لا توجد شرائح منشورة لـ{c}: لن يظهر السلايدر فيها.». To check, open the store and pick the country in its country switcher.

Errors: «اختر أولًا: نسخة من العام أو البدء فارغة.», «ابدأ صفحة هذه الدولة أولًا.», «تعذّر نسخ الصفحة العامة: أحد أقسامها غير صالح. صحّحه في «عام» ثم حاول.» (`country_home_copy_invalid`: one general block or slide fails the normal checks; nothing is started), «يجري الآن تعديل آخر على الصفحة العامة. انتظر لحظة ثم حاول مرة أخرى.» (`country_home_busy`: wait and retry once), «هذه الدولة لم تعد من دول البيع في المتجر.», «المتجر يبيع في دولة واحدة الآن؛ الصفحة العامة هي المستعملة.», «الصفحة الخاصة بكل دولة تحتاج تحديث قاعدة البيانات.», «منشئ الصفحة الرئيسية غير متاح الآن.», «هذا التصميم يتطلب الباقة الاحترافية المدفوعة، ولا تشمله الفترة المجانية.». A country address that cannot be edited now shows only «لا يمكن تعديل هذه الدولة الآن: …» with «افتح «عام»» and no form.

**Class.** Starting a country (copy or empty) and switching its own home or slides on or off are **R**, as for the per-country contacts: the switch changes what that country's customers see, and a start cannot be redone. Editing a started country's blocks or slides follows the same rules as the general ones (only the change the merchant names, for the country they name). Always say which country you edited.

## 4. Banner strips in the design settings

These are settings screens. Change them only when the merchant asks for that exact change.

- **Offers strip** («شريط العروض / Offers strip»), `/{locale}/admin/settings/design/header`: «ما يظهر في الشريط / What the strip shows» (the general announcement text, the strip's own messages, or hide the strip). Own messages: up to 6; text (120 characters per language, at least one language); optional link (a site path or https); «إضافة رسالة / Add message». Row tools «نقل لأعلى», «نقل لأسفل», «حذف» (removed at once, no confirmation). Time per message 3 to 20 seconds (default 6), shown only in the switching mode. «حركة الشريط / Strip motion»: automatic (default), change between messages, or moving all the time. Speed comes from the general settings. [since 3.3.0] Per country: `design.md` §4 (an own strip with no message is hidden in that country).
- **General announcement bar** («شريط الأخبار / Announcement bar»), the General settings page: show it or not; Arabic text and English text (200 characters each); optional link (a site path or http/https); speed 20 to 160 px per second (default 60); colours from the visual identity. Under the super design, the offers strip replaces this bar. [since 3.3.0] Per country: `settings-tree.md` §2b.
- **Category banners** («صور التصنيفات / Category banners»), `/{locale}/admin/settings/design/catalog`: show category banners or not; the category name placed over the picture or below it. Per category: a large-screen picture «صورة الشاشات الكبيرة (مطلوبة)» (**required** for that category), an optional phone picture, «نص قصير» in Arabic and English (140 each), «وصف الصورة لقارئات الشاشة» in Arabic and English (120 each). Buttons: «إضافة صورة / Add banner», «تعديل / Edit», «حفظ الصورة / Save banner», «إلغاء / Cancel», «حذف الصورة / Remove banner» (asks «هل تريد حذف صورة هذا التصنيف؟»). PNG, JPEG or WebP up to 9 MiB. Hint sizes 1440 × 371 and 750 × 563.

## 5. Scheduling

- Only these have dates: the super blocks (per block: «يظهر من / Show from», «يختفي في / Hide at», «مسح / Clear»; hide-at must be after show-from), the offer-slider slides («تظهر من» / «تظهر حتى»), and the countdown end.
- The home slider has no dates.
- Times are in the store's time zone, shown on the screen as «الأوقات بتوقيت المتجر». The default is Asia/Riyadh; the store time zone is set on the General settings page («المنطقة الزمنية للمتجر / Store time zone»).
- The start is included and the end is excluded.
- Before the start, a block shows «يبدأ لاحقاً»; after the end, «انتهى». Only live blocks reach the storefront.

## 6. Order, hide and delete

- Super blocks: move up and down, show or hide, duplicate, delete. There is no drag or number.
- Designer slides: order inside a slide is set with «للأمام» and «للخلف». A whole slide is deleted from the Sliders list, not from the designer.
- Sliders list: order by the «الترتيب / Order» number. The list shows slides in order (lowest first, newest first on ties). «إخفاء / Hide» and «نشر / Publish» change the status; delete asks for confirmation.
- Offers strip messages and designer elements are removed at once.

## 7. Picture and video rules

- Slider and banner pictures: JPEG, PNG or WebP only. GIF and animated files are refused. 10 MB. The server converts them to WebP, keeps the longest side at 2400 px at most, and does not crop them. Cropping for each size is done by the «طريقة الملء» setting (slider) or the size settings (banners).
- Slider video: MP4 or MOV, up to 30 MB and 60 seconds; the sound is removed and the video converted to H.264; a poster picture is taken from it.
- Banner video: MP4 only in the picker, up to 30 MB.
- [since 3.3.0] **Only this store's own uploads.** A slide (general or a country's) may add only pictures and videos uploaded to this store's slider through the panel; any other file path or address is refused (in the designer: «تحقق من الحقول ثم أعد المحاولة.», «مسار الفيديو غير صالح.» or «تعذر حفظ التصميم: بيانات غير صالحة.»; in the older form: «تعذر تنفيذ العملية.»). Older slides keep their files. Upload the merchant's file in the designer; never paste a picture address from elsewhere.
- Category banner: PNG, JPEG or WebP, 9 MiB.

## 8. Conditional states

- Designer: on by default. If the server disables it, or its storage is missing, the panel shows the older form (§2b).
- Caption fields (background and colour, legacy form): only after a database update.
- [since 3.7.1] Home blocks, the offers strip and category banners work in the active paid Pro design. Earlier releases require Signature.
- If the store's super-design storage is missing, the page answers that the home page cannot be saved yet. Report it; do not work around it.
- Digital products block: shown only while digital products are on.
- [since 3.3.0] Country picker on the builder and slider screens: only while two or more countries are served and the database has the update (§3e).

## 9. Procedure for a slide or a banner

1. Ask the merchant for the picture or video, the size it should be used at, the text in both languages, the link and, for a banner, the period it should show.
2. Prepare the picture: a square or wide crop as the merchant wants, under 10 MB, in a scratch folder outside the repository.
3. Enter the slide or block, both languages, and check the frame or size settings.
4. Save. For the designer, save the design; for blocks, press Save on the builder bar.
5. Check the home page on the storefront, in Arabic and English and on a phone width. Check the time window if one was set.
6. Report the slide or block, its picture and its period, and anything you could not check.
