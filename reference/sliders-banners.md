# Sliders and banners

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. `{locale}` is `ar` or `en`. Labels are the panel's text as «Arabic | English». In §2 «Required» means the panel or server refuses the save without it; in §3 (super blocks) «needed» means the block is not shown on the storefront while the field is empty (the save is not refused). The slider designer is on by default; if the panel shows the older form instead, follow §2b.

Two kinds of picture appear on the home page:

- **Home slider** (`السلايدر | Sliders`, sidebar group Content): the rotating slides at the top of the home page. Managed on `/{locale}/admin/sliders`.
- **Banners**: blocks of the home page built in the super design (`/{locale}/admin/settings/design/home`), plus a few banner strips in the design settings (§4). Only the super design has them.

## 1. Where things are

- Sidebar: Content («المحتوى») → Sliders. The Sliders screen has tabs «Pages» and «Sliders».
- `/{locale}/admin/sliders`: list. Button «سلايد جديد | New slider».
- `/{locale}/admin/sliders/new`: opens the designer.
- `/{locale}/admin/sliders/{id}`: opens the designer, or the legacy form if the designer is off.
- `/{locale}/admin/sliders/{id}/design`: the designer for an existing slide.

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

### 2b. The older form (only when the designer is off or its storage is missing)

Fields: العنوان (عربي) / Title (Arabic), العنوان (إنجليزي) / Title (English) (both optional, no limit in the panel; the database stores 200); «خلفية النص / Behind the text» (none, dark plate, or the old dark plate for slides saved before the feature); «لون النص / Text colour» (empty = white); الصورة / Image (required on a new slide; on edit an empty image keeps the old one; recommended 8:3 at 1920 × 720); الترتيب / Sort order (number, default 0); نشط / Active (ON by default).
Buttons: حفظ / Save, رجوع / Back, حذف / Delete (asks «تأكيد الحذف؟ لا يمكن التراجع.»).
On the list: «تعديل السلايد / Edit slider», «إخفاء / Hide» or «نشر / Publish», «حذف».
The «خلفية النص» and «لون النص» fields need a database update; without it they are not shown.

## 3. Banners of the super design

Open `/{locale}/admin/settings/design/home` (titled «الصفحة الرئيسية / Home page»). It is shown only while the super design is the active design. **Writing needs the paid Pro plan**; on other plans the page explains that this design requires Pro.

### 3a. The builder

Title «أقسام الصفحة الرئيسية / Home page blocks». Once the builder has been saved, the General settings section order («واجهة المتجر») no longer changes the `super` home page. A digital block shows «لا يظهر: المنتجات الرقمية متوقفة» while digital products are off. Below the builder, two page options: «المسافة بين الأقسام / Space between blocks» (متقاربة, عادية (default), واسعة) and «محاذاة العناوين / Title alignment» (في الوسط (default), في بداية السطر).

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
| شرائح العرض / Slideshow | 1 | shows the slides of the Sliders screen (§2) |
| brands, digital products, featured products, latest products, offers, store sections | 1 each | lists; no pictures to enter |
| product carousel 12, testimonials 3, FAQ 3, features 4 | as shown | text and lists |

### 3c. Wide banner (the one to use for a plain picture)

| Panel label | Required | Rules |
|---|---|---|
| الصورة أو الفيديو / Image or video | **needed** (the banner is hidden without it) | JPG, PNG or WebP up to 10 MB; or an MP4 up to 30 MB as a video |
| صورة الجوال (اختيارية) / Mobile image (optional) | no | locked until a desktop picture or video exists; removing the desktop picture removes the phone one too |
| فيديو (اختياري) / Video (optional) | no | MP4 |
| وصف الصورة بالعربية / English description | no | 160 characters |
| الرابط (اختياري) / Link (optional) | no | where the banner leads |
| عرض البانر في الصفحة / Width on the page | default «بعرض الشاشة / Full width» | or «بعرض المحتوى / Content width» |
| مقاس الكمبيوتر / Computer size | default 1440 × 371 | each number 100 to 4000 px; ratio between 1:1 and 10:1 |
| مقاس الجوال / Phone size | default 750 × 563 | each number 100 to 4000 px; ratio between 1:2 and 6:1 |
| العنوان على البانر / Title on the banner | no | 60 characters per language |
| سطر ثانٍ تحت العنوان (اختياري) / Second line (optional) | no | 120 characters per language |
| مكان النص بالعرض / Text position across | start (default), center, end | |
| مكان النص بالارتفاع / Text position up and down | top, middle (default), bottom | |
| حجم العنوان / Title size, حجم السطر الثاني / Second-line size | small, medium (default), large, xlarge | |
| لون النص / Text colour | empty = theme colour | |

Input over a length or count limit is refused with the field named; nothing is cut.

### 3d. Other block fields worth knowing

- **Product with banner**: product (needed), picture or video (needed), format large (default) or small, side start or end, title (80), button text (30), a panel or no panel behind the title, text colour.
- **Offer slider**: per slide: picture (a slide with neither picture nor video is skipped), phone video (optional), title (80), subtitle (160), button (30), «تظهر من / Shows from» and «تظهر حتى / Shows until». Block: autoplay 0 to 20 seconds (default 6), standard or tall height, text position, panel, veil or none behind the text, text colour.
- **Countdown**: title (80), text (240), button (30), link, background picture and phone background picture (optional), «ينتهي في / Ends at», after the end: hide (default) or show a message (160).
- **Two banners**: first picture (needed), its caption (60), second picture, its caption (60).
- **Category tiles**: title (80); up to 8 tiles, each a category, an optional picture and an optional other name (40).
- **Image circles**: title (80); size large or small; up to 16 items with a picture, a name (40) and a link.
- **Stories**: title (80); «مدة القصة المصوّرة» 3 to 15 seconds (default 6) for picture stories; up to 20 items, each a cover and video, a title (60) and a linked product.

## 4. Banner strips in the design settings

These are settings screens. Change them only when the merchant asks for that exact change.

- **Offers strip** («شريط العروض / Offers strip»), `/{locale}/admin/settings/design/header`: «ما يظهر في الشريط / What the strip shows» (the general announcement text, the strip's own messages, or hide the strip). Own messages: up to 6; text (120 characters per language, at least one language); optional link (a site path or https); «إضافة رسالة / Add message». Row tools «نقل لأعلى», «نقل لأسفل», «حذف» (removed at once, no confirmation). Time per message 3 to 20 seconds (default 6), shown only in the switching mode. «حركة الشريط / Strip motion»: automatic (default), change between messages, or moving all the time. Speed comes from the general settings.
- **General announcement bar** («شريط الأخبار / Announcement bar»), the General settings page: show it or not; Arabic text and English text (200 characters each); optional link (a site path or http/https); speed 20 to 160 px per second (default 60); colours from the visual identity. Under the super design, the offers strip replaces this bar.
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
- Category banner: PNG, JPEG or WebP, 9 MiB.

## 8. Conditional states

- Designer: on by default. If the server disables it, or its storage is missing, the panel shows the older form (§2b).
- Caption fields (background and colour, legacy form): only after a database update.
- Super blocks, the offers strip and category banners: only when the super design is the active design. Writing needs Pro.
- If the store's super-design storage is missing, the page answers that the home page cannot be saved yet. Report it; do not work around it.
- Digital products block: shown only while digital products are on.

## 9. Procedure for a slide or a banner

1. Ask the merchant for the picture or video, the size it should be used at, the text in both languages, the link and, for a banner, the period it should show.
2. Prepare the picture: a square or wide crop as the merchant wants, under 10 MB, in a scratch folder outside the repository.
3. Enter the slide or block, both languages, and check the frame or size settings.
4. Save. For the designer, save the design; for blocks, press Save on the builder bar.
5. Check the home page on the storefront, in Arabic and English and on a phone width. Check the time window if one was set.
6. Report the slide or block, its picture and its period, and anything you could not check.
