# Delivery

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. Labels are «Arabic / English». Classes as in `settings-tree.md`.

Screen: `/{locale}/admin/delivery`, title «مناطق التوصيل / Delivery zones», sidebar group «المحتوى». Subtitle «المدن والمناطق التي يختار منها العميل عنوان التوصيل، ورسوم كل منطقة.» Counters «مدن», «مناطق», «مناطق نشطة».

Class: adding or editing a city or an area, and changing a fee, is **M** when the merchant names it with its values. Deleting and importing a country are **R**.

## 1. How delivery works

- A customer picks a city, then an area. **The fee is per area**; there is no city fee, no weight rule and no free-delivery threshold.
- Multi-country stores: «دولة التوصيل» tabs (from 2 store countries). Each country has its own cities, areas and fees, in its own currency. A city with no country is shown as «بلا دولة محددة — تُعامل كمدينة في {main}». Writing cities of another country than the main one needs Pro.
- Store pickup is not on this screen: for the main country it is «الاستلام من المتجر» on the payments page; for another market it is «الاستلام من الفرع» on the countries page (`markets.md`).

## 2. City form («مدينة جديدة» / «تعديل المدينة»)

| Label | Required | Rules |
|---|---|---|
| الاسم (عربي), الاسم (إنجليزي) | yes | «اسم المدينة مطلوب.» |
| الترتيب / Sort order | no | 0 or more |
| دولة المدينة (multi-country only) | — | «تظهر المدينة ومناطقها لعملاء هذه الدولة فقط. تغيير الدولة ينقلها إلى تبويب تلك الدولة.» |
| نشط | default on | off = «متوقفة», hidden from customers |

Buttons «حفظ», «إلغاء التعديل».

## 3. Area form («منطقة جديدة» / «تعديل المنطقة»)

| Label | Required | Rules |
|---|---|---|
| المدينة | yes | select |
| الاسم (عربي), الاسم (إنجليزي) | yes | |
| رسوم التوصيل / Delivery fee | no (starts at 0: an area left at 0 delivers free) | 0 or more, two decimals, in that country's currency |
| الترتيب | no | |
| نشط | default on | |

## 4. List

Search «بحث بالاسم…», filter «كل المدن», «عرض مناطقها», «عرض المزيد», «تحديد الكل» / «إلغاء التحديد», bulk «حذف المحدد» and «حذف جميع المدن والمناطق».

## 5. Import a whole country (R)

«استيراد بلد كامل / Import entire country»: choose «اختر البلد», set «السعر الافتراضي للمناطق الجديدة» (default 30), press «تنزيل واستيراد المدن والمناطق», then confirm «تأكيد الاستيراد» (message «سيتم استيراد بيانات البلد وقد يستغرق ذلك عدة ثوانٍ. هل تريد المتابعة؟»).

- There is no file upload: the list comes from a public geography source.
- **The Arabic names come out in English**; the hint says «الأسماء العربية تُحرَّر يدوياً». Plan to edit them.
- Existing areas keep their fee; their name is refreshed and they are switched back on.
- Success: «تم استيراد بيانات البلد. المدن الجديدة: N | المناطق الجديدة: N | المحدّثة: N | السعر الافتراضي: X».

## 6. Delete (R, DANGER)

Dialogs «حذف المدينة», «حذف المنطقة», «حذف المدن المحددة», «حذف المناطق المحددة», «حذف جميع المدن والمناطق», with «حذف نهائي» / «تراجع».

- Deleting a city deletes all its areas («ستُحذف مدينة «{name}» مع {areas} منطقة تابعة لها.»).
- Cities and areas used in saved customer addresses are kept, not deleted («المناطق المستخدمة في عناوين عملاء محفوظة لن تُحذف، ويمكنك إيقافها بدلاً من ذلك.»).
- «حذف جميع المدن والمناطق» needs the word «حذف» typed and acts on the current country tab only.

To stop delivering somewhere without losing data, untick «نشط».

## 7. Procedure

1. Ask for the city, the area names in both languages, the fee and the country.
2. Check that the city or area does not exist already (search).
3. Save, read the notice, then check on the storefront checkout address step only if the merchant asks (do not place an order).
4. Report every city, area and fee you changed with old and new values.
