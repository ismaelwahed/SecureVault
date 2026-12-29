# SecureVault v1.4.0 — Release Notes

**Live Download Page / صفحة التحميل:** [https://ismaelwahed.github.io/SecureVault/](https://ismaelwahed.github.io/SecureVault/)  
**Free Public Release (إصدار عام مجاني بالكامل)**  
**Developer / Publisher**: Eng Ismael Wahed  
**Platform**: Windows 10 / 11 (64-bit, self-contained — no .NET required)

---

## Installer & Verification

| File | Size | SHA256 | VirusTotal |
| --- | --- | --- | --- |
| `SecureVault_Setup.exe` | **75.68 MB** (`79,357,306` bytes) | `CD43FC186F7FDDC0D65E5D03E4E5E14C4F30E69F79516CD8D118E871B5CBADE1` | [Check Hash](https://www.virustotal.com/gui/file/CD43FC186F7FDDC0D65E5D03E4E5E14C4F30E69F79516CD8D118E871B5CBADE1) |

Verify in PowerShell after downloading:

```powershell
Get-FileHash .\SecureVault_Setup.exe -Algorithm SHA256
```

---

## Platform Support & Roadmap / الأنظمة المدعومة وخارطة الطريق

| Platform / النظام | Status / الحالة |
| --- | --- |
| **Windows 10 / 11 (64-bit)** | ✅ **Available Now (`v1.4.0`) / متاح الآن** |
| **Linux** | 🗓️ **Planned for future releases / مخطط له في الإصدارات القادمة** |
| **macOS** | 🗓️ **Planned for future releases / مخطط له في الإصدارات القادمة** |

- **English:**
  - **Current Version (`v1.4.0`)** is available for **Windows 10 / 11 (64-bit)** only.
  - **Upcoming Plans:** Planned support for **Linux** and **macOS** in future releases, alongside continuous updates and new features to make **SecureVault** even stronger, faster, and easier to use.
- **العربية:**
  - **الإصدار الحالي (`v1.4.0`)** متاح حالياً لنظام **Windows 10 / 11 (64-bit)** فقط.
  - **خارطة الطريق القادمة:** دعم أنظمة **Linux** و **macOS** في الإصدارات القادمة، مع تحديثات مستمرة وميزات جديدة لجعل **SecureVault** أقوى، وأسرع، وأسهل في الاستخدام.

---

## Screenshots Preview / لقطات من الإصدار

![SecureVault v1.4.0 Animated Walkthrough](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/demo.gif)

| | |
| :---: | :---: |
| ![Login Screen — English](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/01-login-en.png)<br>**Login Screen (EN)** · شاشة الدخول | ![Login Screen — Arabic RTL](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/02-login-ar-rtl.png)<br>**Login Screen (AR RTL)** · واجهة عربية كاملة |
| ![Main Vault Files](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/03-main-files.png)<br>**Files & Folders** · الملفات والمجلدات | ![Settings Dropdown](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/04-settings-dropdown.png)<br>**Settings Menu** · قائمة الإعدادات |
| ![Secret Notes](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/05-secret-notes.png)<br>**Secret Notes** · الملاحظات السرية | ![Trash](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/06-trash.png)<br>**Trash** · سلة المهملات |
| ![Intruder Tab](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/07-intruder-tab.png)<br>**Intruder Detection (Demo)** · كشف المتطفلين | ![Backup Dialog](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/08-backup-dialog.png)<br>**Backup & Google Drive** · النسخ الاحتياطي |
| ![Preview Dialog](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/09-preview-dialog.png)<br>**In-Memory Preview** · معاينة داخل الذاكرة | ![User Guide](https://raw.githubusercontent.com/ismaelwahed/SecureVault/main/screenshots/10-user-guide.png)<br>**User Guide** · دليل الاستخدام |

---

## What's New in v1.4.0

### English
- **Liquid Glass UI Refresh**: Refined translucent glass styling for sidebar tabs, Settings menu, and key controls while staying fast and lightweight on 4 GB RAM laptops.
- **Encrypted Backup with Real-Time Progress Bar & ETA**: Smooth `0% → 100%` progress indicator with live estimated time remaining when exporting local `.zip` backups or uploading to **Google Drive**.
- **One-Click Google Drive Backup**: Auto-detects Google Drive for Desktop or opens your browser with the backup file highlighted for quick upload.
- **Improved Image Preview Sizing**: Displays small images at their crisp native size without stretching and scales large images cleanly to fit, with a `100% / Fit` toggle.
- **Lightweight Offline-Safe Update Checker**: Check for new versions from the Settings menu (never auto-downloads or executes files).
- **Enhanced Privacy & Publisher Metadata**: Cleaned all visible UI text from internal paths/technical names across all 5 languages (`en`, `ar`, `fr`, `es`, `de`), and updated full publisher metadata (`Eng Ismael Wahed`, `1.4.0.0`).

### العربية
- **واجهة Liquid Glass عصرية**: تحديث تصميم الشريط الجانبي وقائمة الإعدادات والأزرار الرئيسية بطابع زجاجي داكن خفيف وسريع على أجهزة `4 GB RAM`.
- **نسخ احتياطي مشفر بشريط تقدّم لحظي والوقت المتبقي (ETA)**: عرض نسبة الإنجاز (`0% → 100%`) والوقت المتوقع أثناء إنشاء النسخة المشفرة محلياً أو رفعها إلى **Google Drive**.
- **نسخ احتياطي إلى Google Drive بضغطة واحدة**: يكتشف تطبيق Google Drive لسطح المكتب تلقائياً أو يفتح المتصفح مع تحديد الملف مباشرة للرفع السريع.
- **إصلاح أبعاد معاينة الصور**: عرض الصور الصغيرة بدقتها الأصلية دون تمديد وتصغير الصور الكبيرة لتناسب الشاشة مع زر `100% / ملاءمة`.
- **التحقق من التحديثات بأمان**: فحص اختياري لوجود إصدار أحدث من قائمة الإعدادات بدون أي تحميل أو تشغيل تلقائي.
- **خصوصية أوضح للواجهة وبيانات الناشر**: إزالة التفاصيل والمسارات الداخلية من واجهة المستخدم في اللغات الخمس وتحديث بيانات الناشر الرسمية (`Eng Ismael Wahed`, `1.4.0.0`).

---

## Windows SmartScreen Note / ملاحظة SmartScreen

Because this independent release is not signed with a commercial certificate, Windows may display *"Windows protected your PC"* on first run. After verifying the `SHA256` checksum above, click **`More info` → `Run anyway`** (**`معلومات إضافية` ← `التشغيل على أي حال`**).

## Support / الدعم

- **WhatsApp**: [https://wa.me/201096754711](https://wa.me/201096754711)
- **License**: Proprietary, free for personal use (closed-source). Copyright © 2026 **Eng Ismael Wahed**.
