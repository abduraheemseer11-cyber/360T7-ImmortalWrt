# 360T7 ImmortalWrt — AbduRaheem / SAKHR_TECHNOLOGI

مستودع مخصص لبناء فريموير **ImmortalWrt 24.10 (Kernel 6.6)** لراوتر **Qihoo 360T7 (MT7981B)** عبر GitHub Actions، بإعدادات افتراضية مطابقة لفريموير **AbduRaheem / SAKHR_TECHNOLOGI**.

## ⚙️ الإعدادات الافتراضية المدمجة

| العنصر | القيمة |
|---|---|
| الجهاز | Qihoo 360T7 (MediaTek MT7981B, 256MB RAM, 128MB NAND) |
| الإصدار | ImmortalWrt 24.10 (Kernel 6.6) |
| عنوان IP | `192.168.1.20` |
| اسم المضيف | `SAKHR_TECHNOLOGI` |
| شبكة 2.4GHz | `AbduRaheem_2G` (بدون تشفير، isolate=1) |
| شبكة 5GHz | `AbduRaheem_5G` (بدون تشفير، isolate=1) |
| قدرة الإرسال | `40 dBm` (حسب إعدادات الفريموير الأصلي) |
| البلد | `PA` (بنما) |
| الثيم | Argon (`luci-theme-argon`) |
| اللغة الافتراضية | English (`en`) |
| اللغات المتاحة | English + العربية (`luci-i18n-base-ar`) |
| اللغة الصينية | معطّلة بالكامل |
| المنطقة الزمنية | `America/Panama` (`EST5`) |
| منفذ الويب | `80` فقط (uHTTPd، `redirect_https=0`) |
| منفذ HTTPS (443) | مغلق افتراضياً، ويمكن تفعيله لاحقاً من LuCI ← System ← Administration |
| SSH (22) | غير مفعّل افتراضياً (كما في الفريموير الحالي) |

## 📁 ملفات التخصيص

- `files/etc/config/network` — IP `192.168.1.20` وإعدادات الجسر
- `files/etc/config/wireless` — الشبكات اللاسلكية و`txpower 40`
- `files/etc/config/system` — اسم المضيف `SAKHR_TECHNOLOGI` والتوقيت
- `files/etc/config/luci` — الثيم `argon` واللغة `en`
- `files/etc/config/uhttpd` — منفذ `80` فقط
- `immortalwrt/config.360T7-Openwrt-24.10-6.6.bak` — حزم البناء (Argon، العربية، SSL)
- `immortalwrt/diy-part2-T7.2305.sh` — تعديلات البناء

## 🚀 طريقة البناء

1. اذهب إلى تبويب **Actions** في المستودع.
2. اختر سير العمل: **`OpenWrt 360T7 Openwrt-24.10-6.6-Stable`**.
3. اضغط **Run workflow**، واترك:
   - Branch: `main`
   - SSH connection to Actions: `false`
4. اضغط **Run workflow** الأخضر.
5. انتظر 1–2 ساعة حتى انتهاء البناء.
6. بعد اكتمال البناء بنجاح، نزّل ملف الفريموير من قسم **Artifacts** (ملف `sysupgrade.bin`).

> ⚠️ **مهم:** لا تستخدم سير العمل `Extbird` أو `PSW-Extbird` أو `MakeCfg-*` لأنها لا تحتوي تعديلات هذا المستودع. استخدم فقط **Stable**.

## ⚠️ ملاحظات قبل التفليش

- احتفظ بنسخة احتياطية من قسم **Factory / ART** الخاص براوترك قبل أي تفليش؛ فهو يحتوي بيانات معايرة الواي فاي وعنوان MAC.
- الفريموير المبني هو **ImmortalWrt 24.10 (نواة 6.6)**، أحدث من إصدار 23.05 الأصلي، مع الحفاظ على نفس الإعدادات والواجهة والمنافذ.
- لتفعيل HTTPS لاحقاً على المنفذ 443: من واجهة LuCI اذهب إلى **System ← Administration ← HTTP(S) Access**.

## 📌 المصدر

مبني على قالب [redfrog999/360T7-OpenWrt](https://github.com/redfrog999/360T7-OpenWrt) ومصدر [NicolasMe9907/immortalwrt-mt798x-6.6](https://github.com/NicolasMe9907/immortalwrt-mt798x-6.6).