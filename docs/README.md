# Documentation index

The technical documents are currently written in English, except
[14-custom-build-test-report.md](14-custom-build-test-report.md) and
[releases/v0.1.0-rc1.md](releases/v0.1.0-rc1.md), which are in Korean. This
index is bilingual.

## English

| # | Document | Contents |
|---|---|---|
| 00 | [Project status](00-project-status.md) | Current phase, verified device findings, OpenWrt readiness |
| 01 | [GAPD-7500 hardware notes](01-hardware.md) | SoC, memory, radios, ports and board details |
| 02 | [UART capture and current safety boundary](02-uart.md) | Console access, wiring and capture procedure |
| 03 | [Windows duplicate-subnet networking](03-network.md) | Host networking when the router subnet overlaps |
| 04 | [Stock firmware static analysis](04-stock-firmware.md) | Analysis of the original vendor firmware |
| 05 | [Current OpenWrt and LiBwrt support review](05-openwrt-support.md) | Upstream and LiBwrt support status |
| 06 | [Reproducible GAPD-7500 OpenWrt builds](06-openwrt-build.md) | Build requirements and procedure |
| 07 | [Installation strategy and evidence gates](07-install-strategy.md) | Installation approach and safety gates |
| 08 | [Backup and recovery gate](08-backup-and-recovery.md) | MTD backup requirements and recovery conditions |
| 09 | [Test results](09-test-results.md) | Hardware and feature test results |
| 10 | [Current web and packet-capture preparation](10-web-and-packet-capture.md) | Web inspection and capture setup |
| 11 | [Hidden web surface and security audit](11-hidden-web-and-security-audit.md) | Hidden stock pages and security findings |
| 12 | [Official OpenWrt actual-device RAM boot](12-official-openwrt-ram-boot.md) | TFTP transfer and RAM boot log |
| 13 | [Persistent OpenWrt installation on the actual GAPD-7500](13-persistent-openwrt-install.md) | Inactive-slot write, boot selection and verification |
| 14 | [Custom build function test](14-custom-build-test-report.md) | Feature test matrix (in Korean) |
| - | [References](references.md) | External sources |
| - | [Analysis and build toolchain](toolchain.md) | Tools used for analysis and builds |
| - | [Release notes v0.1.0-rc1](releases/v0.1.0-rc1.md) | First public test release (in Korean) |

Related READMEs:

- [Persistent-install helpers](../scripts/device/README.md)
- [Windows network automation](../scripts/windows/README.md)

## العربية

المستندات الفنية مكتوبة حالياً بالإنجليزية، باستثناء
[14-custom-build-test-report.md](14-custom-build-test-report.md) و
[releases/v0.1.0-rc1.md](releases/v0.1.0-rc1.md) المكتوبين بالكورية.

| # | المستند | المحتوى |
|---|---|---|
| 00 | [حالة المشروع](00-project-status.md) | المرحلة الحالية، نتائج الجهاز الحقيقي، جاهزية OpenWrt |
| 01 | [ملاحظات عتاد GAPD-7500](01-hardware.md) | المعالج، الذاكرة، اللاسلكي، المنافذ وتفاصيل اللوحة |
| 02 | [التقاط UART وحدود الأمان الحالية](02-uart.md) | الوصول إلى الطرفية، التوصيل وإجراء الالتقاط |
| 03 | [شبكات Windows ذات الشبكة الفرعية المكررة](03-network.md) | إعداد شبكة الحاسوب عند تداخل شبكة الراوتر |
| 04 | [تحليل ساكن للبرنامج الثابت الأصلي](04-stock-firmware.md) | تحليل برنامج الشركة المصنعة الأصلي |
| 05 | [مراجعة دعم OpenWrt و LiBwrt الحالي](05-openwrt-support.md) | حالة الدعم في OpenWrt و LiBwrt |
| 06 | [بناء OpenWrt قابل للتكرار لـ GAPD-7500](06-openwrt-build.md) | متطلبات البناء وخطواته |
| 07 | [استراتيجية التثبيت وبوابات الأدلة](07-install-strategy.md) | نهج التثبيت وحواجز الأمان |
| 08 | [بوابة النسخ الاحتياطي والاسترداد](08-backup-and-recovery.md) | متطلبات نسخ MTD وشروط الاسترداد |
| 09 | [نتائج الاختبار](09-test-results.md) | نتائج اختبار العتاد والميزات |
| 10 | [تحضير فحص الويب والتقاط الحزم](10-web-and-packet-capture.md) | إعداد فحص الويب والتقاط الحزم |
| 11 | [واجهة الويب المخفية وتدقيق الأمان](11-hidden-web-and-security-audit.md) | صفحات النظام الأصلي المخفية ونتائج الأمان |
| 12 | [الإقلاع في RAM على الجهاز الحقيقي](12-official-openwrt-ram-boot.md) | النقل عبر TFTP وسجل الإقلاع في RAM |
| 13 | [التثبيت الدائم على جهاز GAPD-7500](13-persistent-openwrt-install.md) | الكتابة إلى الشريحة غير النشطة واختيار الإقلاع والتحقق |
| 14 | [اختبار وظائف البناء المخصص](14-custom-build-test-report.md) | مصفوفة اختبار الميزات (بالكورية) |
| - | [المراجع](references.md) | المصادر الخارجية |
| - | [سلسلة أدوات التحليل والبناء](toolchain.md) | الأدوات المستخدمة للتحليل والبناء |
| - | [ملاحظات الإصدار v0.1.0-rc1](releases/v0.1.0-rc1.md) | أول إصدار تجريبي عام (بالكورية) |

ملفات README ذات الصلة:

- [أدوات التثبيت الدائم](../scripts/device/README.md)
- [أتمتة شبكة Windows](../scripts/windows/README.md)
