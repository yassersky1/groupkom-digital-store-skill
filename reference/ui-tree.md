# Product screens: the tree

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. `{locale}` is `ar` or `en`. Labels are the Arabic text as shown, with the English label after the slash. Lines marked **DANGER** delete or replace data: do not press them unless the merchant names the product or the action.

```
Sidebar, group «الكتالوج» / Catalog
├── منتجات المتجر / Store products            /{locale}/admin/store-products
├── أقسام المتجر / Store sections             /{locale}/admin/store-sections
├── تصنيفات المتجر / Store categories         /{locale}/admin/store-categories
├── العلامات التجارية / Brands                /{locale}/admin/store-brands
├── المواصفات / Specifications                /{locale}/admin/specifications
├── الخيارات والإضافات / Options & add-ons    /{locale}/admin/product-options
└── المخزون / Inventory                       /{locale}/admin/inventory
```

The same seven screens form a tab bar on every catalogue screen. The tab names are shorter than the sidebar names: «الأقسام» for «أقسام المتجر» and «التصنيفات» for «تصنيفات المتجر».

The whole sidebar, in order (an item is missing when the store's licence or a switch turns it off): «عام / Overview» (dashboard), «الكتالوج / Catalog» (above), «رقمي / Digital» (only while digital products are on; `digital-products.md`), «المبيعات / Sales» (orders, customers, discounts; `orders-and-customers.md`, `offers-and-coupons.md`), «المحتوى / Content» (pages, sliders, delivery), «التشغيل / Operations» (messaging, live chat, online now, employees), «الإعدادات / Settings» (`settings-tree.md`), «النظام / System» («حول / About», always last). Payments and AI settings are reached from the Settings hub, not the sidebar.

## 1. Store products list — `/{locale}/admin/store-products`

- Title: منتجات المتجر / Store products. Subtitle: «كل منتجات المتجر مع السعر والمخزون وحالة الظهور.»
- Buttons at the top:
  - استيراد منتجات / Import products → `/import`
  - منتج جديد / New product → `/new`
- Search «ابحث بالاسم أو الرقم التسلسلي…», max 120 characters. It also matches the product id and the section, category and brand names, so a serial-number search can return other products: read the SKU column.
- Sort: الأحدث أولاً (default) / الأقدم أولاً / أبجدياً.
- Page size: 10, 20 (default), 50.
- Multi-country stores only: «أسعار ناقصة في دول أخرى (N)» (missing prices in other countries) and, when active, «عرض كل المنتجات».
- Columns: المنتج / Product · القسم والتصنيف / Section & category · السعر / Price · المخزون / Stock · الحالة / Status · الإجراءات / Actions.
- Stock text: «نفد» when 0 or less, «منخفض» when 5 or less.
- Status pills: ظاهر / Visible · مخفي / Hidden · مخفي: نفدت الكمية / Hidden: sold out. A featured product has a star icon (tooltip «مميّز / Featured»), not a pill.
- Multi-country stores: a product with a missing market price has the pill «سعر ناقص: {countries}», linking to its country prices.
- Footer «عرض {from}–{to} من {total}» with «السابق / Previous», «التالي / Next» and page numbers.
- Row icon buttons:
  - إخفاء من المتجر / Hide from store, or إظهار في المتجر / Show in store (changes visibility; only when the merchant asks)
  - تعديل / Edit → `/{locale}/admin/store-products/{id}`
  - **DANGER** حذف / Delete → dialog «حذف «{name}»؟» with «حذف نهائي / Delete permanently» and «تراجع / Keep it». Deletes the product with its pictures and versions. Never press it for entry work.
- Empty states: «لا توجد منتجات بعد» (with «منتج جديد») and «لا توجد منتجات مطابقة» (with «مسح البحث»).
- No bulk actions and no export on this screen.

## 2. New product — `/{locale}/admin/store-products/new`

- Title: منتج جديد / New product.
- After a save: «تم حفظ المنتج. يمكنك إضافة منتج جديد الآن.» with the link «تعديل المنتج المحفوظ». The form then opens empty again, so write down the saved id.
- The form has only one Save button (حفظ / Save) and Cancel (إلغاء / Cancel, back to the list). There is no «save and add another» and no «duplicate».

## 3. Edit product — `/{locale}/admin/store-products/{id}`

Same form as the new screen, plus blocks the new screen does not show:

- **Prices and quantities by country** (own form, own Save «حفظ الأسعار والكميات حسب الدولة»): see `fields.md` §5.
- **Options & add-ons for this product** (own Save «حفظ»): see §6 below.
- The gaps notice above the form («غير معروض في كل الدول») when a market has no price. The new screen shows the same notice after a save, led by «تم الحفظ، لكن بعض الأسعار ناقصة في دول أخرى:».
- Paid Pro designs [since 3.7.1] (Signature only on earlier releases): «الوصف المفصّل» (the long product-page description) and «وسم ترويجي على بطاقة المنتج» (a promo tag on the product card, text up to 24 characters). Fill them only when the merchant gives the text; see `design.md` §5.

After saving the main form the notice is «تم الحفظ.».

## 4. The product form (new and edit)

Legend: «الحقول المعلّمة بـ * مطلوبة، وباقي الحقول اختيارية.» Only the two names, the section and the category are required in the panel; `fields.md` lists the rest.

Sections, top to bottom:

1. **بيانات المنتج / Product details**
   - الاسم (عربي) / Name (Arabic) *
   - الاسم (إنجليزي) / Name (English) *
   - الرقم التسلسلي / Serial number (shown as SKU in the list)
   - Translation helper: English is filled from the Arabic name after 600 ms while the English field is empty (not for text over 2000 characters). A manual button «ترجمة إلى الإنجليزية», the status line «ترجمة تلقائية إلى الإنجليزية أثناء الكتابة» or «الترجمة التلقائية متوقفة لهذا الحقل» with «استئناف», and «استخدام الترجمة» / «تأكيد استبدال الإنجليزية» appear. The text is sent to the store's AI provider. Always read the result before saving.
2. **التصنيف / Catalog placement**
   - القسم / Section * (placeholder «القسم»)
   - التصنيف / Category * (disabled until a section is chosen; shows only that section's categories)
   - العلامة / Brand (default «—», meaning none)
3. **السعر والمخزون / Price and stock**
   - السعر / Price (default 0; hint «يُحفظ 0 إذا تُرك فارغاً.»)
   - المخزون / Stock (default 0; same hint)
   - When versions are saved, the panel overwrites both with the lowest version price and the sum of version stock.
4. **النشر / Publishing**
   - نشط / Active (default ON for a new product)
   - مميز / Featured (default OFF)
   - إخفاء المنتج عند نفاد الكمية / Hide when out of stock (default ON for a new product; disabled while Active is off). If the server database is not updated, the switch says it cannot be saved yet.
5. **مساعد الكتابة / Writing assistant** (shown when the licence includes AI; while no provider is set it shows «اختر مزوّد الذكاء الاصطناعي واحفظ المفتاح والموديل أولاً.» and a link to the AI settings, which an agent does not change). Each request uses the merchant's AI provider (paid tokens), at most 60 requests an hour per store.
   - Length: مختصر / Concise (default) or مفصّل / Detailed
   - ملاحظات للكاتب / Notes for the writer (max 300)
   - اقرأ الصورة الرئيسية أيضاً / Also read the main image (ON by default)
   - اكتب المسودات / Write drafts → per draft: استخدم هذا النص / Use this text, استبدل النص الحالي / Replace current text, تراجع / Undo, أعد الكتابة / Rewrite, تجاهل / Discard. Drafts are saved only by the form's Save.
   - Use this for drafts only when the merchant asks. Check every draft.
6. **الوصف / Description**
   - الوصف (عربي) / Description (Arabic), 3 rows
   - الوصف (إنجليزي) / Description (English), with the same translation helper
7. **الظهور في محركات البحث / Search engine listing** (when the database supports it). «اختياري. إن تركته فارغاً يُستخدم اسم المنتج ووصفه كما هو الآن.»
   - عنوان البحث بالعربية / Arabic search title (max 160)
   - عنوان البحث بالإنجليزية / English search title (max 160)
   - وصف البحث بالعربية / Arabic search description (max 320)
   - وصف البحث بالإنجليزية / English search description (max 320)
8. **الوسائط / Media**
   - الصورة / Image (one file, image types only). Guidance: «لأفضل نتيجة، نوصي بصورة بنسبة 1:1 وأبعاد 1200 × 1200 بكسل. يمكنك الرفع بأي نسبة؛ التحذير أدناه غير مانع.» A warning appears when the shape differs by more than 8%, and it does not block. There is no control to remove the main image.
   - معرض الصور / Gallery (several files). Each saved gallery picture has a tick box, ticked by default. **Saving replaces the gallery with the ticked pictures**, so never untick an existing picture unless the merchant asks to remove it. A gallery file that fails to upload is dropped silently and the save goes ahead: count the gallery after saving.
   - فيديوهات المنتج / Product videos: up to 5 MP4 files, 15 s each, 30 MB each, sound removed. Buttons: ↑ Move up, ↓ Move down, إزالة / Remove, إضافة فيديو / Add video (disabled at 5).
9. **المواصفات / Specifications** (when at least one specification section exists)
   - Line under the heading: «المواصفات: نسخ المنتج، ولكل نسخة سعرها ومخزونها…».
   - إضافة صف مواصفات / Add specification row. A new row starts with the **first value of every section already selected**: change each select to the right value, or to «—» (none). Each row: one select per section, السعر / Price, المخزون / Stock, الرقم التسلسلي / Serial number, إزالة / Remove.
   - **Every save replaces all version rows.** On an edit, the rows already on the screen must stay on the screen and be saved again.
   - Multi-country stores with 2 or more markets: per row, a price and quantity for each other market, «اقترح سعرًا / Suggest a price», «الكمية / Quantity», and «لا يُباع في {country} / Not sold in {country}».
10. Footer: حفظ / Save (submit), إلغاء / Cancel (back to the list).

## 5. Prices and quantities by country (edit screen only)

- Table: الدولة / Country · متاح / Available (tick box) · السعر / Price · الكمية / Quantity.
- The main country's price and quantity are read-only («السعر والكمية الأساسيان / Base price and quantity»); they come from the form above. **Its «متاح» tick box is editable** while another market is editable: unticking it hides the product in the main country. Never untick it unless the merchant asks.
- A blank price for another market = not shown there («بدون سعر = غير معروض»). An unserved country carries «غير معروضة».
- With versions, the grid has a price and quantity cell per version per market, and «لا يُباع في {country}».
- «اقترح سعرًا» appears next to any empty price of a served market, with or without versions. It is the platform's ratio suggestion; use it only with the merchant confirming each suggested price (`rules.md` §3).
- A second market needs Pro (or a trial). On any other plan the notice is «باقتك تتضمن دولة واحدة. الأسعار في الدول الأخرى تحتاج باقة Pro.»
- Success: «تم حفظ الأسعار والكميات حسب الدولة.» Errors: `invalid_value` (a price or quantity is wrong), `plan_required`, `unknown_specification`.
- Save: «حفظ الأسعار والكميات حسب الدولة».

## 6. Options & add-ons for this product (edit screen only)

Section «الخيارات والإضافات لهذا المنتج», with its own Save «حفظ». The whole section disappears if its data cannot load.

- القوالب المرتبطة / Attached templates: tick boxes, ↑ ↓ ordering, at most 10. «إدارة القوالب» opens the template screens (§9).
- Groups of this product only: select نوع المجموعة / Group type, then «+ إضافة مجموعة» (default type: single).
- Each group: heading «المجموعة N · <type>», ↑ ↓, حذف / Remove.
  - الاسم بالعربية / Name in Arabic *, الاسم بالإنجليزية / Name in English * (max 160 each)
  - إلزامي / Required (ON by default, except for text notes)
  - Group types:
    - اختيار واحد / Pick one (single): no extra fields
    - اختيار عدة خيارات / Pick several (multiple): أقل عدد / Minimum, أكبر عدد / Maximum
    - توزيع كمية / Split a quantity (quantity_mix): العدد المطلوب توزيعه / Number to split (default 10)
    - ملاحظة نصية / Text note (text): أقصى عدد للأحرف / Maximum characters (default 200, max 500)
- Each choice (heading «الخيار N», ↑ ↓, «حذف»): «+ إضافة خيار»; both names; تغيير السعر / Price change (default 0; negative values refused); أقصى كمية / Maximum quantity (not for single); متاح / Available (ON by default); صورة / Picture (PNG, JPEG or WebP; رفع صورة / Upload picture, إزالة الصورة / Remove picture); تغيير السعر في الدول الأخرى / Price change in other markets (only when paid and other markets exist); منتج مرتبط / Linked product (search «ابحث باسم المنتج», at least 2 characters, up to 20 results; «بدون ربط», «إلغاء الربط»; «المنتج المرتبط لم يعد موجوداً» when the target was deleted). A free choice shows «خيار مجاني: مجاني في كل الدول.»; country problems are listed under «تنبيهات الدول».
- Mix block «العدد المطلوب حسب المواصفات» appears only when a split-quantity group exists.
- Limits: 40 groups per product, 60 choices per group.

## 7. Products import — `/{locale}/admin/store-products/import`

- Title: استيراد منتجات من Excel / Import products from Excel.
- تنزيل القالب / Download template (header-only Excel file). رجوع إلى المنتجات / Back to products.
- Step 1 «١. اختر الملف / Choose a file» (with the help blocks «ترتيب الأعمدة» and «قواعد الاستيراد»):
  - ملف Excel (.xlsx), first sheet only, at most 2 MB and 2000 rows.
  - التصنيف الافتراضي / Default category (for rows without one; «— بدون —» means none).
  - إنشاء التصنيفات غير الموجودة تلقائياً / Create missing categories automatically (created under the first section, only when importing).
  - فحص الملف / Validate file, then استيراد المنتجات / Import products (enabled only after a clean check of the same file and options).
- If the file or options change after the check: «تغيّر الملف أو الخيارات منذ آخر فحص…»; check again.
- Step 2 «٢. راجع النتيجة / Review the result»: counts (صفوف / Rows, قابلة للاستيراد / Importable, فارغة / Blank, أخطاء / Errors, تنبيهات / Warnings, تصنيفات جديدة / New categories), a list of blocking errors, a list of warnings, and the first 50 rows.
- Success: «تم استيراد المنتجات بنجاح. (N)» with «عرض المنتجات». Imported products are created active with stock 0 (see `rules.md` §6).

## 8. Catalogue sub-screens

**Store sections** — `/{locale}/admin/store-sections`
- Title: الأقسام / Sections. Fields: الاسم (عربي), الاسم (إنجليزي) (both required), نشط / Active. Save: حفظ. No picture.
- **DANGER:** deleting a section deletes its categories and every product in them (database cascade). The dialog only says «سيُحذف هذا العنصر نهائياً من المتجر. لا يمكن التراجع.» Never delete a section without the merchant's explicit order naming it, and tell them first how many products it holds.

**Store categories** — `/{locale}/admin/store-categories`
- Fields: the two names, القسم / Section (all required), نشط / Active, optional صورة / Image (3:2, 1200 × 800 guidance).
- **DANGER:** deleting a category deletes every product in it (database cascade), with the same short dialog. Same rule as sections.

**Brands** — `/{locale}/admin/store-brands`
- Fields: the two names (required), نشط / Active, optional image (4:3, 800 × 600 guidance).
- Deleting a brand clears the brand of its products.

**Taxonomy list (sections, categories, brands)**
- The editor form's heading is «إضافة جديد» (new) or «تعديل» (editing). Its buttons: حفظ / Save and the link إلغاء التعديل / Cancel edit. «تعديل ترتيب العرض» / «إغلاق الترتيب» opens the order editor (drag, ↑ ↓, حفظ الترتيب / Save order).
- Filter: الكل / All, الظاهرة / Visible, المخفية / Hidden, with counts. Sort: «ترتيب العرض في المتجر» (default), «الاسم (أ ← ي)», «الاسم (ي ← أ)», «الأحدث أولاً», «الأقدم أولاً». Search «ابحث بالاسم العربي أو الإنجليزي…». 10 rows per page.
- Row icons: show or hide, edit (pen icon, tooltip «تعديل»), **DANGER** delete (dialog «حذف نهائي» / «تراجع»).

**Specifications** — `/{locale}/admin/specifications`
- These are product versions (size, storage, colour), not store sections.
- Form «الأقسام / Sections»: the two names * and الترتيب / Sort order.
- Form «الخيارات / Options»: القسم / Section *, القيمة (عربي) / Value (Arabic) *, القيمة (إنجليزي) / Value (English) *, الترتيب / Sort order.
- Tables with a حذف / Delete button on each row. **DANGER:** delete posts at once, with no confirmation and no edit, and it deletes every product version row that uses that value or section (the product's shown price and stock are not recomputed). Do not press it.

**Inventory** — `/{locale}/admin/inventory`
- **Read only.** No field and no save: stock is changed only in the product form (main country) or in its country grid (other markets).
- Button تصدير Excel / Export Excel. Country select «المخزون في دولة» (from 2 store countries up).
- Cards: نشط / Active, نفد المخزون / Out of stock, مخزون منخفض / Low stock, المخزون / Stock. In another country the first card is «السعر» (priced items) and the table adds «متاح» and «بدون سعر = غير معروض».
- Tables: نفد المخزون, مخزون منخفض (1 to 5 units), الأعلى مخزوناً (top 10), كل العناصر (first 100 rows).

**Options list** — `/{locale}/admin/product-options`
- Heading «قوالب الخيارات». «+ قالب جديد / + New template» → `/product-options/new`. Each row shows its group and product counts. Empty: «لا توجد قوالب بعد…». No delete on the list. At most 200 templates per store.

**Template editor** — `/{locale}/admin/product-options/{id}`
- Title «قالب جديد» or «تعديل القالب». Fieldset «اسم القالب» with «الاسم بالعربية» and «الاسم بالإنجليزية» (160 each), then the same groups editor as §6, the list «مستخدم في:» (products using it) and «رجوع إلى القوالب». Buttons: حفظ / Save, **DANGER** حذف القالب / Delete template (browser dialog «حذف القالب يزيله من كل المنتجات المرتبطة به. الطلبات السابقة لا تتغير. هل تريد المتابعة؟»).

## 9. Legacy screens

The old PHP product screens are still routed (for example `/admin/store-products/import` without a locale). Use only the `{locale}/admin` screens above. The legacy import page has a broken success check and is not atomic: do not use it.
