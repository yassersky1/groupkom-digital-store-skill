# Employees, licence, updates and account security

Checked for skill 2.1.0 against the platform source of release 3.3.0, in code, not in a signed-in session. Parts marked with a release exist only from that release on (`SKILL.md` §6). Labels are «Arabic / English». Classes as in `settings-tree.md`.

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
- [since 3.3.0] **Release notes** (read only). With an update available, the box «ملاحظات الإصدار» / "Release notes" above «تحديث الآن» shows the notes of the offered release in the page language, else in the other language with «لم تُكتب ملاحظات هذا الإصدار بالعربية؛ تظهر بالإنجليزية.»; without notes: «لا تتوفر ملاحظات إصدار لهذا التحديث.». After an update, «ما الجديد في الإصدار X» / "What is new in version X" shows the notes of the installed version (nothing when they are not known). An agent may read them to the merchant; it never presses «تحديث الآن» (O).
- Release control panels («Prepare», «Publish») appear only on the platform's own development install and are O.

## 2b. [since 3.3.0] Store management skill card (on the About page)

The card «مهارة إدارة المتجر» / "Store management skill" shows on every store; it only links out and shows no version number.

- Lead «ملف إرشادي تعطيه لوكيل الذكاء الاصطناعي الذي تستخدمه ليدير متجرك من لوحة التحكم كما تفعل أنت.» / "A guidance file you give to the AI agent you use, so it can run your store from the control panel the way you do."
- «يأتي التحميل دائمًا بأحدث نسخة من مصدرها الأصلي. إن كانت لدى وكيلك نسخة أقدم فاستبدلها بهذه.» / "The download always brings the newest version from its original source. If your agent has an older copy, replace it with this one."
- Button «تحميل مهارة إدارة المتجر» / "Download the store management skill": downloads the newest skill as a zip made by GitHub from the skill's public repository (`SKILL.md` and `reference/` inside one top folder). It is the only link on the card.
- Safety line «يعمل الوكيل في متصفحك أنت بعد أن تسجّل الدخول بنفسك. لا تعطه كلمة مرور ولا رمز تحقق أبدًا.» / "The agent works in your own browser after you sign in yourself. Never give it a password or a verification code."
- **O for the agent**: the merchant downloads the skill and gives it to their agent; an agent never downloads, installs or replaces skills for the merchant. Where the skill comes from: `SKILL.md` §6.

## 3. Licence (on the About page; `/{locale}/admin/licence` redirects there)

- The card shows the plan (ستاندرد / Standard, برو / Pro), its state («مجاني», «فعّال», «فترة تجريبية», «منتهي», «موقوف», «تعذّر التحقق», «غير مُدار»), the end date, the Pro features (live chat, AI, staff) and «معرّف النسخة».
- Pro adds several markets, advanced designs, live chat, AI tools and employees. [since 3.7.1] All five advanced designs require paid Pro. On earlier releases only Signature requires paid Pro, while the other presets are available in the trial. Product options are on every open plan.
- «تحديث الحالة / Refresh status»: R, harmless.
- **O (the merchant's own money steps):** «اختر خطة متجرك» (`/admin/licence/plans`), «متابعة الدفع» on the checkout page (creates a real paid order and may open the payment page), «أرسل إثبات التحويل» / «إرسال للمراجعة», «إعادة محاولة الدفع», «إلغاء الطلب». An agent may explain the plans and prices shown; the merchant chooses and pays.
- A closed licence closes the store to visitors («انتهى ترخيص المتجر») and leaves only About in the panel: report it, do nothing else.

## 4. Account security — `/{locale}/admin/account-security` (top bar «أمان الحساب»)

All **O**. Profile «بيانات المدير» (e-mail, «اسم العرض للدردشة» 120, current password, authenticator code, «حفظ البيانات»); «تغيير كلمة المرور» (new password at least 8; signs out); «المصادقة الثنائية» (set up with «بدء إعداد التطبيق» and «تأكيد التفعيل», or **«تعطيل المصادقة الثنائية»: no confirmation dialog, needs password and code, signs out**); passkeys «الدخول السريع عبر Passkey» (add, list, «إلغاء» with a browser dialog).

[since 3.6.0] «حساب تطبيق الإدارة» in Account security shows the app email, creation, password change, and deletion controls. It needs no setup on the store, but the app signs in only to stores registered with Groupkom (the store directory); a store missing there cannot be used from the app until the owner of the platform registers it. Live chat in the app follows the store's live chat licence like the web inbox. The section is missing only if the store's operator switched the app off or the update is not finished (an agent cannot switch it on; tell the merchant to contact the operator). The app keeps working while the store is closed for maintenance. Wrong app passwords are slowed down after five failures for ten minutes, but the correct password still signs in. After the owner recovers the dashboard password, the app account is disabled and its sessions end: set a new app password in this section. The merchant confirms the dashboard password and configured second factor. A password change or deletion revokes all app sessions. The email address identifies the app account and its store. The app account is independent of store mailboxes and the dashboard account.

[since 3.8.1] «إشعارات تسجيل الدخول / Login notifications» (O) lets the administrator choose «إشعارات واتساب / WhatsApp notifications» and save with their current password and, if enabled, authenticator code. When WhatsApp is off the registered owner's email still receives sign-in alerts. Turning WhatsApp off requires connected owner email. The merchant changes this preference themselves.

[since 3.8.1] «بيانات الحساب وطرق الدخول / Account details and sign-in methods» groups the remaining account settings into sections that expand when selected.

The agent never opens these forms to act, never reads out a setup key or link, and never suggests turning two-factor off. If the merchant wants a change here, they do it themselves.

## 5. Sign-in pages

See `operating-the-panel.md` §1. Recovery (`/admin-recover`) and owner activation (`/admin-activate`) are the merchant's own steps (O).
- [since 3.3.0] Account security, the staff password page and the passkey panel may show «محاولات كثيرة بكلمة المرور الحالية. حاول مرة أخرى بعد قليل (حتى ساعة).» / "Too many current-password attempts. Try again later (up to one hour)." or «التحقق من كلمة المرور غير متاح مؤقتاً. حاول لاحقاً.» / "Password checks are temporarily unavailable. Try again later." The agent never changes account security; it only reports these to the merchant.
- [since 3.3.0] The same limit notice also appears after five wrong authenticator codes on these panels (the code budget is shared with the sign-in two-factor step: `operating-the-panel.md` §1).
