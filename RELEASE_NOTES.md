# SecureVault v1.4.1 — Release Notes

**Live Download Page / صفحة التحميل:** [https://ismaelwahed.github.io/SecureVault/](https://ismaelwahed.github.io/SecureVault/)  
**Free Public Release (إصدار عام مجاني بالكامل)**  
**Developer / Publisher**: Eng Ismael Wahed  
**Platform**: Windows 10 / 11 (64-bit, self-contained — no .NET required)

---

## Installer & Verification

| File | Size | SHA256 | VirusTotal |
| --- | --- | --- | --- |
| `SecureVault_Setup.exe` | **75.69 MB** (`79,362,559` bytes) | `B000BA2AAFDA986FB5F02ABFCB9082B87FA58F361280B1D71A066CB12B03C856` | [Check Hash](https://www.virustotal.com/gui/file/B000BA2AAFDA986FB5F02ABFCB9082B87FA58F361280B1D71A066CB12B03C856) |

Verify in PowerShell after downloading:

```powershell
Get-FileHash .\SecureVault_Setup.exe -Algorithm SHA256
```

---

## Platform Support & Roadmap / الأنظمة المدعومة وخارطة الطريق

| Platform / النظام | Status / الحالة |
| --- | --- |
| **Windows 10 / 11 (64-bit)** | ✅ **Available Now (`v1.4.1`) / متاح الآن** |
| **Linux** | 🗓️ **Planned for future releases / مخطط له في الإصدارات القادمة** |
| **macOS** | 🗓️ **Planned for future releases / مخطط له في الإصدارات القادمة** |

- **English:**
  - **Current Version (`v1.4.1`)** is available for **Windows 10 / 11 (64-bit)** only.
  - **Upcoming Plans:** Planned support for **Linux** and **macOS** in future releases, alongside continuous updates and new features to make **SecureVault** even stronger, faster, and easier to use.
- **العربية:**
  - **الإصدار الحالي (`v1.4.1`)** متاح حالياً لنظام **Windows 10 / 11 (64-bit)** فقط.
  - **خارطة الطريق القادمة:** دعم أنظمة **Linux** و **macOS** في الإصدارات القادمة، مع تحديثات مستمرة وميزات جديدة لجعل **SecureVault** أقوى، وأسرع، وأسهل في الاستخدام.

---

## What's New in v1.4.1

### English
- **Password-Protected Uninstall**: Optional uninstall protection (`uninstall.guard`) secured with salted **PBKDF2-HMAC-SHA256** hashing and a masked bilingual password prompt inside the Windows uninstaller (supports custom password or reusing your Master Password).
- **Guaranteed Vault Safety**: Uninstalling removes only application files—your encrypted vaults remain untouched and safe on disk. Creating a new vault inside the installation folder is now blocked to prevent accidental loss, and the uninstaller shows a clear confirmation notice.
- **Gentle 30-Day Backup Reminder**: Non-intrusive indicator dot/badge on Settings and the Backup dialog when no backup exists yet or more than 30 days have passed since your last backup (zero annoying popups).
- **UI Polish**: Widened `BackupDialog` to `560px` so both Google Drive buttons sit cleanly with generous spacing and zero clipping.
- **Updated Publisher Metadata**: Bumped all binaries and installer metadata to `1.4.1.0` (`Eng Ismael Wahed`).

### العربية
- **حماية إلغاء التثبيت بكلمة مرور**: خيار حماية إزالة التثبيت (`uninstall.guard`) ببصمة مملّحة (**Salted PBKDF2-HMAC-SHA256**) مع نافذة كلمة مرور مقنّعة ثنائية اللغة داخل مُزيل التثبيت في ويندوز (يمكن استخدام كلمة مرور مخصصة أو كلمة المرور الرئيسية).
- **ضمان أمان الخزنة بالكامل**: إزالة التثبيت تحذف ملفات البرنامج فقط وتُبقي خزنتك المشفرة آمنة دون مساس، مع منع إنشاء خزنة جديدة داخل مجلد تثبيت البرنامج وإظهار رسالة تأكيد واضحة قبل الإزالة.
- **تذكير هادئ بالنسخ الاحتياطي (كل 30 يوماً)**: نقطة/شارة لطيفة على زر الإعدادات وقائمة النسخ الاحتياطي إذا لم تُؤخذ نسخة بعد أو مرّ أكثر من 30 يوماً (بدون أي نوافذ مزعجة).
- **تحسين تصميم نافذة النسخ الاحتياطي**: توسيع `BackupDialog` إلى `560px` لظهور أزرار Google Drive بوضوح ومساحة مريحة دون أي اقتصاص.
- **تحديث بيانات الإصدار والناشر**: ترقية جميع الملفات التنفيذية والمثبّت إلى `1.4.1.0` (`Eng Ismael Wahed`).

---

## Screenshots Preview / لقطات من الإصدار

![SecureVault Animated Walkthrough](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/demo.gif)

| | |
| :---: | :---: |
| ![Login Screen — English](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/01-login-en.png)<br>**Login Screen (EN)** · شاشة الدخول | ![Login Screen — Arabic RTL](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/02-login-ar-rtl.png)<br>**Login Screen (AR RTL)** · واجهة عربية كاملة |
| ![Main Vault Files](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/03-main-files.png)<br>**Files & Folders** · الملفات والمجلدات | ![Settings Dropdown](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/04-settings-dropdown.png)<br>**Settings Menu** · قائمة الإعدادات |
| ![Secret Notes](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/05-secret-notes.png)<br>**Secret Notes** · الملاحظات السرية | ![Trash](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/06-trash.png)<br>**Trash** · سلة المهملات |
| ![Intruder Tab](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/07-intruder-tab.png)<br>**Intruder Detection (Demo)** · كشف المتطفلين | ![Backup Dialog](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/08-backup-dialog.png)<br>**Backup & Google Drive** · النسخ الاحتياطي |
| ![Preview Dialog](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/09-preview-dialog.png)<br>**In-Memory Preview** · معاينة داخل الذاكرة | ![User Guide](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/10-user-guide.png)<br>**User Guide** · دليل الاستخدام |

---

## Windows SmartScreen Note / ملاحظة SmartScreen

Because this independent release is not signed with a commercial certificate, Windows may display *"Windows protected your PC"* on first run. After verifying the `SHA256` checksum above, click **`More info` → `Run anyway`** (**`معلومات إضافية` ← `التشغيل على أي حال`**).

## Support / الدعم

- **WhatsApp**: [https://wa.me/201096754711](https://wa.me/201096754711)
- **License**: Proprietary, free for personal use (closed-source). Copyright © 2026 **Eng Ismael Wahed**.
