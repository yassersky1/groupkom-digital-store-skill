---
name: store-product-entry
description: Add or update physical products in a Store-platform-core store through its control panel (admin). Use when a merchant gives you the panel link plus an image folder (on their device or in Google Drive) and asks you to enter products, or sends a product or price list to load. Covers every product screen and button, required and optional fields in Arabic and English, images cropped to the recommended 1:1 frame, prices per selling country (central bank rate for other currencies), specifications (versions with their own price), options and paid add-ons, the Excel import, checking the result on the storefront, and, when the merchant asks, the home slider and banners.
---

# Store product entry

> **Skill version 1.2.0** (2026-11-30; changelog at the end). **Version:** matches the Pro release 3.2.0 source (store-platform-core commit `12b18d0`, branch `dev/server`, 2026-11-30). Release 3.2.0 was suggested, not yet published: the last published release on that date was 3.1.3. If the panel differs from this skill, the panel wins; report the difference.

Enter physical products into a store on this platform the way the merchant would: through the control panel, screen by screen, field by field, in Arabic and English. Digital products have their own screens and are out of scope unless the merchant asks for them.

Read only the reference you need:

- `reference/ui-tree.md`: every screen, tab, button and route on the product path, and the sidebar tree.
- `reference/fields.md`: every product field with its Arabic and English label, required or optional, limits, and what to type.
- `reference/rules.md`: images, prices and markets, versions (specifications), options and add-ons, linked products, Excel import, storefront check.
- `reference/sliders-banners.md`: the home slider (designer and older form), the super-design banners and block types, the offers strip, the announcement bar, category banners, scheduling, and the steps to enter a slide or a banner.
- `reference/settings-tree.md`: every settings screen and field, each marked merchant, restricted or owner-only, plus the buttons that act without confirmation.
- `reference/pages-and-contacts.md`: the store's pages (system pages, the contact-us page, page links in the footer), every contact detail with where it is typed and where it shows, and the per-country contact switches.

## 1. Hard rules

1. Work only through the control panel of the store the merchant names. Never touch the database, server files, configuration or secret files, or another store.
2. Stay inside the scope the merchant named. Products are the default. Sliders and banners (`reference/sliders-banners.md`) and settings (`reference/settings-tree.md`), pages and contact details (`reference/pages-and-contacts.md`) are in scope only when the merchant names the exact change. In settings, change only the fields the tree marks as merchant fields, and never a restricted or owner-only one. Never type a secret, password or code. Never touch staff, licence, updates, or the copyright line (it is fixed platform text).
3. Forbidden without an explicit order from the merchant, in that message: stopping a market; touching any customer (changing, deleting, blocking, or messaging them); purging live chat; closing the store for maintenance; disabling two-factor. "Explicit order" means the merchant names the action and the target. Silence, a general request to "finish the job", or a similar action on another item is not an order.
4. Never invent facts. Names, prices, sizes, materials, origin, warranty or any health or medical claim come from the merchant or from the product's own data. A description you draft from what the merchant gave you is marked as a draft in your report.
5. An unknown main price is never saved. The panel turns an empty main price into 0.00, which would sell the product for free, so ask the merchant first. Price 0 is only for a product the merchant says has no price. An empty price in another market is correct: it means "not sold there" (see `rules.md` §3).
6. Forbidden without an explicit order for that product: deleting, unpublishing, archiving or modifying any product that already existed before this job (its name, price, stock, pictures, versions, options, countries or visibility). Creating new products is allowed. If a new product has the same name as an old one, stop and ask (rule 8).
7. Sign-in may ask for a captcha, a two-factor code or a passkey. The merchant completes those steps. Never bypass, guess or store them. Never write a password, code or session value into a file, a note, the report or a URL.
8. Stop and ask, in one message that lists every question, when: a price cannot be verified; a product matches an existing one (same name in either language and same main price); you cannot tell which pictures belong to products; a category, brand or option the merchant names does not exist (ask before creating it); or the panel contradicts this skill.

## 2. Inputs to collect before touching the panel

- The panel link (`https://<store domain>/ar/admin`, or `/en/admin`; the screens are the same) and a working sign-in by the merchant.
- The image source: a local folder on the merchant's device, or a Drive folder. For Drive, the folder must be shared with you or the merchant must provide exported copies. Ask which files are product photos if the folder holds other images too.
- Per product: Arabic name, English name (translate it yourself only if the merchant wants that), main price, category, brand, description if any, stock if known, versions (sizes, colours, storage: each with its price), options and paid add-ons (choices, price changes, linked products).
- The store's markets: open `/ar/admin/settings/countries` and read the list «دول المتجر» (read only). Note the main country, its currency, and each other market and currency.

Ask for every missing mandatory item in one message, not one by one.

## 3. Procedure for each product

1. Search the product list (`/ar/admin/store-products`) for the Arabic and English names. A match with the same main price is a duplicate: ask before continuing.
2. Classify the product: simple; versions («المواصفات», specifications); customer choices and paid add-ons («الخيارات والإضافات», options); or a choice that is another store product (linked product). A product can be several of these.
3. Prepare its pictures in a scratch folder outside the repository (`rules.md` §1).
4. Open `/ar/admin/store-products/new` and fill every section from top to bottom: required fields first, then optional ones, in both languages (`fields.md`).
5. Enter the price for the main market, then for each other market (`rules.md` §3).
6. Add versions and options when the classification says so (`rules.md` §4 and §5).
7. Save. Read the notice. If the panel names a field, fix that field and save again. Write down the new product's id and its admin link.
8. Check the product on the storefront (`rules.md` §7).
9. Move to the next product. Do not start the next product before the current one is saved or reported as blocked.

For many products that need only the basic fields, the Excel import is faster (`rules.md` §6). Pictures, versions and options still need the form.

## 4. Report to the merchant

Write the report in the merchant's language (Arabic unless they wrote otherwise). Keep it short:

- A table per product: names (AR and EN), id and admin link, status (published or draft), main price and each market price, the rate source and date for every converted price, pictures used and skipped (with the reason), versions and options added.
- Warnings: drafted descriptions, rounded prices, empty prices, products kept as drafts and why.
- The open questions, once.

Say clearly what you did not verify.

## Changelog

- **1.2.0** (2026-11-30): added `reference/pages-and-contacts.md`: the pages (system pages cannot be deleted or renamed; hiding «تواصل معنا» removes the contact page, the top-bar contact and the invoice's contact details), every contact detail with its typed place and where it shows, and the per-country contact switches (an empty field is hidden in a country with its own contacts, with no fallback). Matched to the Pro release 3.2.0 source (`12b18d0`).
- **1.1.0** (2026-11-30): added `reference/sliders-banners.md` (home slider, super-design banners, offers strip, announcement bar, category banners, scheduling) and `reference/settings-tree.md` (every settings screen with merchant, restricted and owner-only classes). Scope rules: sliders, banners and settings only on the merchant's named change; forbidden without an explicit order: stopping a market, touching any customer, changing or deleting an existing product, closing the store for maintenance, purging live chat, disabling two-factor. Matched to the Pro release 3.2.0 source (`12b18d0`).
- **1.0.0** (2026-11-30): first full product version. Price rule corrected: an unknown main price is never saved, because the panel stores an empty main price as 0.00. Added `reference/ui-tree.md`, `reference/fields.md` and `reference/rules.md`.
