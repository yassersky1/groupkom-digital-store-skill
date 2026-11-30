# Employees, licence, updates and account security

Checked against the platform source `12b18d0` (dev/server, 2026-11-30), in code, not in a signed-in session. Labels are «Arabic / English». Classes as in `settings-tree.md`.

These screens hold people's access and the store's money and code. An agent reads them; it changes almost nothing.

## 1. Employees — `/{locale}/admin/employees` (needs the staff feature, Pro)

- There are no roles or permissions: «الموظفون مشغّلو لايف شات فقط عند تفعيل الميزة — لا يوجد جدول صلاحيات تفصيلي (admin مقابل employee).» An employee signs in at `/{locale}/staff-login` and reaches only live chat and their own password. The merchant (admin) has everything.
- Add «إضافة موظف»: «الاسم الكامل», «اسم المستخدم», «كلمة المرور» (all required, password at least 6). New employees are active.
- Row: inline edit (name, user name, «كلمة مرور جديدة (اختياري)», «حفظ»), «تفعيل» / «إيقاف» (no confirmation; stopping ends their sessions), **DANGER** «حذف» («تأكيد حذف الموظف؟», English buttons "Confirm" / "Cancel").
- Class: reading is allowed; add, edit, stop, start and delete are **R**. **Passwords are typed by the merchant**, never chosen or typed by the agent.
- Notices: «تم إضافة الموظف.», «تم تحديث الموظف.», «تم تفعيل الموظف.», «تم إيقاف الموظف وإبطال جلساته.», «تم حذف الموظف.». A duplicate user name shows only «تحقق من الحقول المطلوبة.».

## 2. About and updates — `/{locale}/admin/updates` (sidebar «حول / About»)

- Read: «اسم المنتج», «الإصدار المثبّت / Installed version», «حالة التحديث», the available version when there is one. Name the installed version in every report.
- «التحقق من التحديثات / Check for updates»: only reads («تم فحص حالة التحديث.»). R, harmless.
- **«تحديث الآن / Update now» is O**: it installs a new platform version on the merchant's store («تأكيد تطبيق التحديث الموقّع على هذا التثبيت؟»). Never press it, even when asked in passing; the merchant presses it.
- Release control panels («Prepare», «Publish», «Promote») appear only on the platform's own development install and are O.

## 3. Licence (on the About page; `/{locale}/admin/licence` redirects there)

- The card shows the plan (ستاندرد / Standard, برو / Pro), its state («مجاني», «فعّال», «فترة تجريبية», «منتهي», «موقوف», «تعذّر التحقق», «غير مُدار»), the end date, the Pro features (live chat, AI, staff) and «معرّف النسخة».
- What Pro adds: several countries and markets, the design library (trial included) and the `super` design (paid Pro only, not the trial), live chat, the AI assistant and tools, employees. Product options are on every open plan.
- «تحديث الحالة / Refresh status»: R, harmless.
- **O (the merchant's own money steps):** «اختر خطة متجرك» (`/admin/licence/plans`), «متابعة الدفع» on the checkout page (creates a real paid order and may open the payment page), «أرسل إثبات التحويل» / «إرسال للمراجعة», «إعادة محاولة الدفع», «إلغاء الطلب». An agent may explain the plans and prices shown; the merchant chooses and pays.
- A closed licence closes the store to visitors («انتهى ترخيص المتجر») and leaves only About in the panel: report it, do nothing else.

## 4. Account security — `/{locale}/admin/account-security` (top bar «أمان الحساب»)

All **O**. Profile «بيانات المدير» (e-mail, «اسم العرض للدردشة» 120, current password, authenticator code, «حفظ البيانات»); «تغيير كلمة المرور» (new password at least 8; signs out); «المصادقة الثنائية» (set up with «بدء إعداد التطبيق» and «تأكيد التفعيل», or **«تعطيل المصادقة الثنائية»: no confirmation dialog, needs password and code, signs out**); passkeys «الدخول السريع عبر Passkey» (add, list, «إلغاء» with a browser dialog).

The agent never opens these forms to act, never reads out a setup key or link, and never suggests turning two-factor off. If the merchant wants a change here, they do it themselves.

## 5. Sign-in pages

See `operating-the-panel.md` §1. Recovery (`/admin-recover`) and owner activation (`/admin-activate`) are the merchant's own steps (O).
