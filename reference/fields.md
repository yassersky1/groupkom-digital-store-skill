# Product fields

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. Labels are the panel's Arabic text, then the English text. «Panel required» means the form refuses the save without it; «server required» means the save API refuses it. Keys are the names the save API reads; you do not type them, but they explain the errors you see.

Required to save: the section, the category (which must belong to that section), the Arabic name and the English name. Every other field is optional. The main price still needs an answer (see `rules.md` §3): an empty main price is saved as 0.00.

## 1. Product details

| Panel label | Key | Required | Limits and rules |
|---|---|---|---|
| القسم / Section | `section_id` | panel and server | must exist |
| التصنيف / Category | `category_id` | panel and server | must exist and belong to the section; the list shows only that section's categories |
| العلامة / Brand | `brand_id` | no | «—» = none |
| الاسم (عربي) / Name (Arabic) | `name_ar` | panel and server | up to 200 characters |
| الاسم (إنجليزي) / Name (English) | `name_en` | panel and server | up to 200 characters |
| الرقم التسلسلي / Serial number (shown as SKU) | `serial_number` | no | up to 200 characters; not checked for uniqueness by the save, so search the list first (the search also matches names and ids, so read the SKU column) |
| الوصف (عربي) / Description (Arabic) | `description_ar` | no | free text |
| الوصف (إنجليزي) / Description (English) | `description_en` | no | free text |

The English name can be filled from the Arabic name by the panel's translation helper. Read the suggested text before saving.

## 2. Price, stock and publishing

| Panel label | Key | Required | Limits and rules |
|---|---|---|---|
| السعر / Price | `price` | no (see `rules.md` §3) | 0 or more, two decimals; an empty field is saved as 0.00 |
| المخزون / Stock | `stock` | no | whole number, 0 or more; a negative value is saved as 0 |
| نشط / Active | `is_active` | no | the panel starts a new product ON; when the field is missing from a request the server treats it as off |
| مميز / Featured | `is_featured` | no | default off |
| إخفاء المنتج عند نفاد الكمية / Hide when out of stock | `hide_when_out_of_stock` | no | default ON for a new product; while it is ON and the product has no stock, the product is hidden |

Visibility: a product shows when it is active and either has stock or its hide switch is off. With versions, stock is the sum of the version stock and the price shown is the lowest version price.

## 3. Search listing (SEO), optional

| Panel label | Key | Limits |
|---|---|---|
| عنوان البحث بالعربية / Arabic search title | `meta_title_ar` | 160 characters; longer text is cut silently |
| عنوان البحث بالإنجليزية / English search title | `meta_title_en` | 160 characters |
| وصف البحث بالعربية / Arabic search description | `meta_description_ar` | 320 characters |
| وصف البحث بالإنجليزية / English search description | `meta_description_en` | 320 characters |

If left empty, the product's name and description are used. The panel's hints («حتى 60 حرفاً تقريباً», «بين 120 و155 حرفاً») are guidance only.

## 4. Pictures and videos

| Panel label | Key | Limits |
|---|---|---|
| الصورة / Image | `image_path` | one main picture; upload it first; JPEG, PNG or WebP; 10 MB; 8000 px per side; the server re-encodes it to WebP with the longest side at most 2400 px. Recommended frame 1:1, 1200 × 1200 px |
| معرض الصور / Gallery | `gallery_paths` | several pictures, same rules; saving replaces the gallery with the ticked ones |
| فيديوهات المنتج / Product videos | `video_paths` | up to 5; MP4 with H.264; 15 s each; 30 MB each; sound removed |

There is no control to remove the main picture. To remove it, ask the merchant to do it in the panel or tell them the panel cannot do it yet.

## 5. Prices by market (edit screen)

Shown on the edit screen, one row per market. The main market's price and quantity are read-only and take the values above; its «متاح» tick box is editable and unticking it hides the product in the main country.

| Panel label | Limits and rules |
|---|---|
| متاح / Available | on or off for that market |
| السعر / Price | empty = not sold there; 0 or more; at most 99,999,999.99; more decimals are rounded to two; a negative or too large value refuses the whole save (`invalid_value` in the grid, `invalid_country_price` through the product form), and nothing is saved |
| الكمية / Quantity | whole number, 0 or more; a fraction is refused |

A second market needs the Pro plan. The currency of each market is set on the countries page (`/{locale}/admin/settings/countries`).

## 6. Versions (المواصفات)

Shown only when specification sections exist. One row per version:

| Panel label | Rules |
|---|---|
| one select per specification section | a new row starts with the first value of each section selected; pick the right value per section, «—» means none; a row with no value is dropped silently |
| السعر / Price | 0 or more |
| المخزون / Stock | whole number, 0 or more |
| الرقم التسلسلي / Serial number | optional; up to 255 characters |
| per-market price and quantity (multi-market stores) | same rules as §5; «لا يُباع في {country}» marks a version as not sold there |

Every save replaces all version rows. Send the complete set on every save.

## 7. Options and add-ons (الخيارات والإضافات)

Separate Save button, on the edit screen. The rules are in `rules.md` §5 and the screens in `ui-tree.md` §6. Short form:

| Item | Rules |
|---|---|
| group name (AR and EN) | both required, 160 characters each |
| group type | `single`, `multiple` (minimum and maximum), `quantity_mix` (number to split), `text` (maximum characters, up to 500) |
| choice names (AR and EN) | both required, 160 characters each |
| choice price change | required, 0 or more, at most two decimals |
| choice maximum quantity | whole number, 1 to 1000 |
| choice picture | PNG, JPEG or WebP |
| linked product | another product of the same store |
| template name (AR and EN) | 160 characters each |

Limits: 40 groups per product, 30 groups per template save, 60 choices per group, 10 templates per product, 200 templates per store.

## 8. Specification sections and values (set up once, then used)

| Panel label | Required | Notes |
|---|---|---|
| الاسم (عربي) / (إنجليزي) of a section | both | check the existing sections first to avoid a duplicate name |
| القيمة (عربي) / القيمة (إنجليزي) of an option | both | belongs to one section |
| القسم / Section (for an option) | yes | |

Create these only when the merchant asks for a new version type. Deleting one is a DANGER action and needs the merchant's explicit request: it posts at once, without confirmation, and deletes every product version row that uses it.

## 9. Error messages

| Code | What it means | What to do |
|---|---|---|
| `validation` | a required field is missing, or a picture, video or gallery path is invalid | fill the named field, or upload the picture again |
| `section_not_found`, `category_not_found`, `brand_not_found` | the choice was deleted or no longer matches | reload the form and choose again |
| `video_too_many` | more than 5 videos | remove one |
| `video_*` codes | video limits (length, size, format) | use a shorter or smaller MP4 |
| `stock_visibility_schema_required` | the database is not updated for this release | report it to the merchant; do not work around it |
| `invalid_country_price`, `invalid_value` | a market price or quantity is wrong | enter a positive number (whole number for a quantity), or leave the price empty |
| `plan_required` | a second market needs the Pro plan | report it; do not work around it |
| `unsupported_format`, `animated`, `too_large_bytes`, `bad_dimensions`, `too_many_pixels`, `corrupt`, `empty_file`, `invalid_file` | the picture is not JPEG, PNG or WebP, is animated, over 10 MB, over 8000 px per side or 32 MP, broken or empty | prepare the file again (`rules.md` §1) |
| `encode_failed`, `output_invalid`, `memory_budget`, `busy`, `upload_failed` | the server could not process the picture now | wait a minute and upload again; report it if it repeats |
| `save_failed` | the database refused the save; nothing was written | report it with the values you typed |
| any other code | the save failed | check the required fields and try again; report it if it repeats |
