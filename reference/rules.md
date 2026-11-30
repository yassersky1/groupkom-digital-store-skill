# Rules for product entry

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. Field keys in `code font` are the names the save API uses; `fields.md` maps them to the panel labels.

## 1. Pictures

- Upload each picture first, then save the product with the path the upload returns. The save never accepts a web address.
- Accepted: JPEG, PNG and WebP, detected by the file content (not the extension). Maximum 10 MiB per file, 8000 px per side, 32 megapixels. Animated images are refused.
- The server re-encodes every picture to WebP and shrinks the longest side to at most 2400 px. Metadata is removed.
- Recommended frame: 1:1, 1200 × 1200 px. This is guidance only; the panel never blocks a picture for its shape. You still crop, because the merchant asked for the recommended size:
  - crop to a square around the product so it is centred and fully visible; never stretch;
  - work in a scratch folder outside the repository and keep the originals untouched;
  - name the files `<short-name>-<n>.webp`.
- `image_path` is the main picture (one). Additional pictures go to the gallery, in the order given. If the merchant gives no order, use the file name order and say so.
- Skip what is not a product photo: logos, banners, screenshots, receipts, duplicates. Ask when unsure.
- Option pictures (choices with a picture) use the same upload.

## 2. Videos

- MP4 with an H.264 video stream. Maximum 15 seconds, 30 MiB, 5 per product, width and height up to 4096 px and 12 megapixels. The panel recommends 4:5 at 1080 × 1350.
- The server removes the audio, so the stored video is silent.
- If the store's server cannot process video, the upload is refused: report it.
- Videos are optional. Do not add one the merchant did not give you.

## 3. Prices and markets

**Currencies.** The store has one main currency. It is set on the countries page (`/ar/admin/settings/countries`, list «دول المتجر»): the main market's currency code. Each other market has its own currency. The platform never converts an amount: each market's price is the number typed into that market's field.

**Main price.**
- The price is stored with two decimals (`price`, DECIMAL(10,2)).
- The panel turns an empty price field into 0.00. So an unknown main price must not be saved. Ask the merchant first.
- Price 0 is only for a product the merchant says has no price. Keep the form's default 0 then and touch nothing else.

**Other markets.**
- An empty market price means "not sold there". The product is hidden in that market. The platform does not copy the main price into it.
- The merchant's rule: when a price for another currency is not given, compute it from the central bank rate of that market's currency, and type the result into that market's price field. The platform does not store the rate or the formula. Keep the source for the report.

**Calculation.**
1. Take the official middle rates of both currencies published by the central bank of the relevant country (or the same central bank's cross rate) for the same date. Both rates must be quoted per the same unit (for example per 1 USD).
2. target price = main price × (target rate ÷ main rate).
3. Round to two decimals (round half up). The platform cannot store a third decimal, so KWD, BHD, OMR, JOD, TND, IQD and LYD values are also rounded to 0.01. Say so in the report.
4. If no official rate can be obtained for a date, leave that market's price empty and ask. Do not use another site's rate without the merchant's agreement.
5. Report for each converted price: the currency, the rate used, the date and the source address.

**Platform suggestion.** The panel's «اقترح سعرًا» button uses the median ratio between this product's prices in that country and its main price; when the product has none, the ratio of other products of the same category (the panel then says «محسوب من أسعارك في {country} لمنتجات نفس التصنيف.»). When it cannot compute, it shows a reason instead. It is not a central bank rate. It never saves by itself. Do not use it as the central bank rule. It may be used only as a cross-check, and only with the merchant's agreement.

**Discounts.** The product has no sale-price field. Offers live on the discounts screen (`offers-and-coupons.md`): a percentage offer applies in every country, a fixed-amount offer only in the main country. Create one only when the merchant asks for it.

## 4. Versions (specifications, «المواصفات»)

- A version is a row: one selected value per specification section (for example storage or colour), its own price (0 or more), its own stock (0 or more), an optional serial number and optional market cells.
- The values must already exist in the specifications screen. Create a section or value only when the merchant asks.
- A row without any selected value is dropped silently.
- **Every product save replaces all its version rows.** Omitting the rows on an edit deletes them all. When editing a product that has versions, read the current rows first and send the full set again.
- The product list shows the lowest version price and the sum of version stock.

## 5. Options and add-ons («الخيارات والإضافات»)

- Group types:
  - `single`: the customer picks one choice;
  - `multiple`: several choices, with a minimum and a maximum;
  - `quantity_mix`: quantities across choices that add up to a total (a fixed total, or one total per specification value, e.g. 10 roses or 20 roses);
  - `text`: a note from the customer, maximum 1 to 500 characters (default 200).
- Limits: 40 groups per product; 30 groups per request; 60 choices per group; a name at most 160 characters (groups, choices and templates); at most 10 templates per product; at most 200 templates per store; quantity 1 to 1000.
- A choice needs a price change, 0 or more, with at most two decimals (format `^\d{1,8}(\.\d{1,2})?$`). Negative price changes are refused.
- Names: both languages for every group and every choice.
- Linked product: a choice can point to another product of the same store. In this version it does not reduce that product's stock.
- Required group: a product whose required group cannot be answered in a market cannot be bought there. Tell the merchant when you create one.
- Not supported: options on digital products, option-level stock, options that change delivery.
- Options are saved through their own section of the product form, not through the product's main save.

## 6. Excel import (bulk path)

- Only `.xlsx`, at most 2 MiB and 2000 data rows. Download the template from the import screen and use its header row exactly:

  | Column | Header | Used |
  |---|---|---|
  | A | NO | ignored |
  | B | CATEGORY | yes |
  | C | (blank) | no |
  | D | (blank) | no |
  | E | BARCODE | yes (stored as the serial number) |
  | F | ENGLISH NAME | yes |
  | G | ARABIC NAME | yes |
  | H | PRICE | yes |
  | I | ENGLISH DESCRIPTION | yes |
  | J | ARABIC DESCRIPTION | yes |

- Per row: PRICE is required. CATEGORY may be empty when a default category is chosen on the import screen; without either the row fails with `category_not_found`. A name is required in at least one language (the form requires both, so fill both).
- Category matching is by name and can match a part of a name. Use exact category names and read the preview warnings (`category_approximate`).
- A missing category can be created automatically under the first section, but only when the import asks for it.
- The import does not bring stock, pictures, brand, versions, options, SEO fields, market prices or videos.
- **Imported products are created active with stock 0, so they stay hidden until stock is entered** (their «hide when out of stock» switch is on). Add stock afterwards in each product's form; the inventory screen is read-only.
- Preview is read-only. Commit is all or nothing: one bad row or file error writes nothing.
- Duplicates are detected by barcode, or by the same name pair in the same category. Fix the file, do not force it.
- Avoid rows whose CATEGORY cell repeats a header word (`no`, `category`, `barcode`, `name`, `price`, `description`, `english`, `arabic`): the import skips them silently.
- Do not use the old PHP import page. It is not atomic and reports failure even after rows were written.

## 7. Visibility and stock

- A product is visible when it is published (its switch is on) and either has stock or its «hide when out of stock» switch is off. In the main country its «متاح» tick (country grid) must also be on; in another market it needs a price there and its «متاح» tick on.
- The «hide when out of stock» switch defaults to on for new products, so a product with no stock stays hidden.
- With versions, stock is the sum of the version stock.
- The category and the section of the product must be active as well.
- The platform has no draft state. The published switch is the only one. Say so when the merchant asks for a draft: keep it unpublished and report it.
- The API treats a missing publish flag as off. The panel form starts the switch on for a new product. Check the switch on screen before saving.

## 8. Text limits

- Names: at most 200 characters (the database limit).
- SEO title: at most 160 characters. SEO description: at most 320 characters. The platform cuts longer text silently, so keep within the limits yourself.
- Serial number (barcode, SKU): at most 200 characters. It is not checked for uniqueness by the save, so search the list for an existing serial before saving.

## 9. Save errors

When a save fails, the panel names the field or the error. Fix that field and save again. The codes you will meet:

- `validation`: a required field is missing, or a picture, video or gallery path is invalid.
- `section_not_found`, `category_not_found`, `brand_not_found`, `not_found`: a choice is missing or was deleted. Reload the form.
- `video_too_many`: more than 5 videos.
- `video_schema_required`, `stock_visibility_schema_required`: the server is missing a database update. Report it to the merchant; do not work around it.
- `invalid_country_price` (product form) or `invalid_value` (country grid): a market price is negative or too large, or a quantity is not a whole number.
- Picture codes (`unsupported_format`, `too_large_bytes`, `animated` and others): see `fields.md` §9.
- `save_failed`: the database refused the save and nothing was written. Report it with the field values you typed.

## 10. Storefront check

- Product pages use the numeric id only: `/{locale}/products/{id}` (for example `/ar/products/123`). There is no slug to set.
- After saving, check on the storefront:
  - name in both languages;
  - the price for the main market and for each other market you entered;
  - the pictures, cropped and in order;
  - the versions and the options, if any;
  - that the product appears in its category when it is published and has stock.
- Check each market with the country switch. A product with no price in a market must not appear there, and that is correct.
- The storefront and the browser can keep an old page or script for a while; reload hard (or open a private window) before reporting that a change did not appear (`operating-the-panel.md` §9).
- If the storefront name is empty in one language, the other language is shown. Do not rely on that: fill both.
