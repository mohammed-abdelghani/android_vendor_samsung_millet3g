<!-- SPDX-License-Identifier: Apache-2.0 -->

# android_vendor_samsung_millet3g

<a id="english"></a>
## English

Generated vendor partition tree for `millet3g` (Samsung Galaxy Tab 4 8.0 3G).

[العربية](#arabic)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

## Overview

This repository is the vendor-side output location for the `millet3g` device in the Evolution X build. Its files mirror the output of `device/samsung/millet3g/setup-makefiles.sh` (via `tools/extract-utils`). The committed state includes the generated makefiles plus the proprietary blobs, sourced from the upstream `S3NEO/android_vendor_samsung_millet3g` repository (`lineage-17.1` branch); the Samsung binaries remain governed by their own terms and are not covered by this repository's license.

Contents:

| File | Role |
| ---- | ---- |
| `BoardConfigVendor.mk` | Vendor board configuration included by `device/samsung/millet3g/BoardConfig.mk`. |
| `millet3g-vendor.mk` | Vendor product makefile inherited by `device.mk`. |
| `Android.mk` | Makefile entry guarded by `ifeq ($(TARGET_DEVICE),millet3g)`. |
| `Android.bp` | Empty Soong namespace declaration. |

## Status and verification scope

- Verified in this repository: generated makefiles present; `proprietary/` contains the blobs imported from upstream `lineage-17.1` (`libsec-ril.so`).
- Not verified: on-device behavior of these blobs under Evolution X (Android 10); upstream pinned them for lineage-17.1. Re-extraction from SM-T331 stock firmware is still recommended to confirm hashes.

## Features

- Placeholder vendor tree that the extraction scripts populate at build time.
- Keeps the manifest-defined `vendor/samsung/millet3g` path present for the build system.

## Architecture

```mermaid
flowchart LR
    SRC["stock ROM or device (adb)<br/>Samsung blobs"] --> EX["extract-files.sh / setup-makefiles.sh<br/>(this repository)"]
    EX --> OUT["vendor/samsung/millet3g<br/>BoardConfigVendor.mk,<br/>millet3g-vendor.mk, blobs"]
```

## Devices

| Device (codename / model) | SoC | Architecture | DTS file (kernel repo) | defconfig (kernel repo) | UART / console | Storage | Build verified | Runtime verified | Hardware status |
| ------------------------- | --- | ------------ | ---------------------- | ----------------------- | -------------- | ------- | -------------- | ---------------- | --------------- |
| millet3g / SM-T331 (Tab 4 8.0 3G) | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-millet3geur-r02.dts` | `arch/arm/configs/evolution_millet3g_defconfig` | Not documented | eMMC | No | No | Not tested |

## Getting started

This tree is populated by the device tree's scripts, not edited by hand:

```bash
# From device/samsung/millet3g inside the Evolution X tree:
./extract-files.sh            # fills this tree with blobs and generated makefiles
./setup-makefiles.sh          # regenerates makefiles only
```

The scripts were verified to require the full source tree (`tools/extract-utils/extract_utils.sh`); running them outside it exits with status 1.

## Repository layout

```
android_vendor_samsung_millet3g/
├── Android.bp               # generated Soong namespace (empty)
├── Android.mk               # generated makefile guarded by TARGET_DEVICE
├── BoardConfigVendor.mk     # generated vendor board config (header only)
├── millet3g-vendor.mk     # generated vendor product makefile (header only)
├── docs/ scripts/           # (none — see README only)
└── LICENSE                  # Apache-2.0 license text
```

## Customizing

Do not hand-edit generated files; changes belong in `device/samsung/millet3g` (blob lists) or `device/samsung/millet3g-common` (common blobs) so they survive regeneration.

## Known limitations

- The committed tree contains no binaries; a build requires running the extraction scripts against a stock ROM or device.
- `Android.bp`'s header comment references `device/samsung/s3ve3gjv/setup-makefiles.sh` — a copy-paste artifact from the generator template; the actual generator is `device/samsung/millet3g/setup-makefiles.sh`.

## Safety and disclaimer

Extracting blobs from a real device uses `adb pull` and does not modify the device, but flashing the resulting images does. Follow the warnings in the device tree documentation.

## Documentation index

| Document | Description |
| -------- | ----------- |
| [README.md](README.md) | This file |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute changes and submit patches |
| [SECURITY.md](SECURITY.md) | How to report security issues |
| [NOTICE](NOTICE) | Copyright and attribution notices |

## Contributing and security reporting

Contributions are submitted as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_vendor_samsung_millet3g`). See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

Generated files carry Apache-2.0 headers; the license text is in [LICENSE](LICENSE). The proprietary blobs this tree receives are Samsung binaries governed by their own terms and are not covered by this license.

## Credits

Evolution X extract-utils for the generation flow; Samsung for the proprietary binaries.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

شجرة partition المورد المولّدة لـ `millet3g` (‏Samsung Galaxy Tab 4 8.0 3G‏).

[English](#english)

## نظرة عامة

هذا المستودع هو موقع مخرجات جانب المورد (vendor) لجهاز `millet3g` في بناء Evolution X. تُطابِق ملفاته مخرجات `device/samsung/millet3g/setup-makefiles.sh` (‏عبر `tools/extract-utils`). وتحتوي الحالة المودَعة على ملفات makefiles المولّدة بالإضافة إلى الـ blobs المملوكة، المستوردة من مستودع `S3NEO/android_vendor_samsung_millet3g` ‏(فرع `lineage-17.1`)؛ وتظل ثنائيات Samsung خاضعة لشروطها الخاصة وغير مشمولة بترخيص هذا المستودع.

المحتويات:

| الملف | الدور |
| ----- | ----- |
| `BoardConfigVendor.mk` | تهيئة بورد المورد التي يتضمّنها `device/samsung/millet3g/BoardConfig.mk`. |
| `millet3g-vendor.mk` | ملف makefiles المنتج للمورد الذي يرثه `device.mk`. |
| `Android.mk` | مدخل makefile محروس بـ `ifeq ($(TARGET_DEVICE),millet3g)`. |
| `Android.bp` | تصريح نطاق Soong فارغ. |

## حالة المشروع ونطاق التحقق

- تم التحقق في هذا المستودع: وجود ملفات makefiles المولّدة؛ ويحتوي `proprietary/` على الـ blobs المستوردة من upstream `lineage-17.1` ‏(`libsec-ril.so`).
- لم يتم التحقق من: سلوك هذه الـ blobs على الجهاز تحت Evolution X (‏أندرويد 10)؛ فقد ثبّتها upstream لـ lineage-17.1. يُنصح بإعادة الاستخراج من firmware ستوك لـ SM-T331 لتأكيد البصمات. لم يُوصَل عتاد.

## المزايا

- شجرة مورد نائبة يملؤها سكربتا الاستخراج وقت البناء.
- تُبقي مسار `vendor/samsung/millet3g` المعرف في الـ manifest موجودًا لنظام البناء.

## المعمارية

```
+---------------------------+     extract-files.sh /      +------------------------------+
| stock ROM or device (adb) | --> setup-makefiles.sh  --> | vendor/samsung/millet3g    |
| (Samsung blobs)           |     (this repository)       | BoardConfigVendor.mk,        |
+---------------------------+                            | millet3g-vendor.mk, blobs  |
                                                           +------------------------------+
```

## الأجهزة

| الجهاز (الاسم الرمزي / الطراز) | المعالج | المعمارية | ملف DTS (مستودع النواة) | defconfig (مستودع النواة) | UART / وحدة التحكم | التخزين | التحقق من البناء | التحقق من التشغيل | حالة العتاد الفعلي |
| ----------------------------- | ------ | --------- | ---------------------- | ------------------------ | ------------------ | ------- | ---------------- | ----------------- | ----------------- |
| millet3g / SM-T331 (‏Tab 4 8.0 3G) | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-millet3geur-r02.dts` | `arch/arm/configs/evolution_millet3g_defconfig` | غير موثّق | eMMC | لا | لا | لم يُختبر |

## البدء السريع

تُملأ هذه الشجرة عبر سكربتات شجرة الجهاز وليس بالتحرير اليدوي:

```bash
# من داخل device/samsung/millet3g في شجرة Evolution X:
./extract-files.sh            # يملأ هذه الشجرة بـ blobs وملفات makefiles مولّدة
./setup-makefiles.sh          # يعيد توليد ملفات makefiles فقط
```

تم التحقق من أن السكربتين يتطلبان شجرة المصدر الكاملة (`tools/extract-utils/extract_utils.sh`)؛ ويخرجان بالرمز 1 خارجها.

## هيكل المستودع

```
android_vendor_samsung_millet3g/
├── Android.bp               # نطاق Soong مولّد (فارغ)
├── Android.mk               # makefile مولّد محروس بـ TARGET_DEVICE
├── BoardConfigVendor.mk     # تهيئة بورد مورد مولّدة (ترويسة فقط)
├── millet3g-vendor.mk     # ملف makefiles منتج مورد مولّد (ترويسة فقط)
├── LICENSE                  # نص رخصة Apache-2.0
└── scripts/                 # أداة check-docs.sh
```

## التخصيص

لا تحرّر الملفات المولّدة يدويًا؛ فالتغييرات تنتمي إلى `device/samsung/millet3g` (‏قوائم blobs) أو `device/samsung/millet3g-common` (‏blobs مشتركة) لتنجو من إعادة التوليد.

## القيود المعروفة

- لا تحتوي الشجرة المودَعة أي ثنائيات؛ فالبناء يتطلب تشغيل سكربتات الاستخراج على ROM مصنع أو جهاز.
- ترويسة `Android.bp` تشير إلى `device/samsung/s3ve3gjv/setup-makefiles.sh` — أثر نسخ ولصق من قالب المولّد؛ والمولّد الفعلي هو `device/samsung/millet3g/setup-makefiles.sh`.

## السلامة وإخلاء المسؤولية

استخراج blobs من جهاز فعلي يستخدم `adb pull` ولا يعدّل الجهاز، لكن فلاش الصور الناتجة يعدّل. اتبع تحذيرات وثائق شجرة الجهاز.

## فهرس الوثائق

| الوثيقة | الوصف |
| ------- | ----- |
| [README.md](README.md) | هذا الملف |
| [CONTRIBUTING.md](CONTRIBUTING.md) | كيفية المساهمة وإرسال التصحيحات |
| [SECURITY.md](SECURITY.md) | كيفية الإبلاغ عن الثغرات الأمنية |
| [NOTICE](NOTICE) | إشعارات حقوق النشر والإسناد |

## المساهمة والإبلاغ الأمني

تُقدَّم المساهمات كطلبات سحب إلى مستودع GitHub (`github.com/mohammed-abdelghani/android_vendor_samsung_millet3g`). راجع [CONTRIBUTING.md](CONTRIBUTING.md) و[SECURITY.md](SECURITY.md).

## الترخيص

تحمل الملفات المولّدة ترويسات Apache-2.0؛ ونص الترخيص في [LICENSE](LICENSE). الملفات الثنائية المملوكة التي تستقبلها هذه الشجرة ثنائيات Samsung تخضع لشروطها الخاصة ولا يشملها هذا الترخيص.

## الاعتمادات

extract-utils الخاص بـ Evolution X لتدفق التوليد؛ وSamsung للثنائيات المملوكة.

</div>
