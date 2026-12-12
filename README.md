# Makka IPTV

IPTV player app for Samsung Tizen and LG webOS smart TVs.

تطبيق مكه IPTV لتشغيل قنوات الـ IPTV على شاشات سامسونج الذكية (Tizen) وشاشات LG الذكية (webOS).

## Packages / الملفات

| File | Platform |
| --- | --- |
| `MakkaIPTV_Samsung_Tizen.wgt` | Samsung Tizen smart TVs |
| `MakkaIPTV_LG_webOS.ipk` | LG webOS smart TVs |

Current version: **v1.4.0**

الإصدار الحالي: **1.4.0**

## Install on Samsung / التثبيت على سامسونج

1. Download `MakkaIPTV_Samsung_Tizen.wgt` from the Releases page.
2. Open Apps2Samsung, add the downloaded file, and install it to the TV.
3. Apps2Samsung signs the package with your own Samsung certificate while installing, so you do not need to sign it yourself.

١. نزّل ملف `MakkaIPTV_Samsung_Tizen.wgt` من صفحة الإصدارات.
٢. افتح Apps2Samsung، ضيف الملف، وثبّته على الشاشة.
٣. التطبيق بيوقّع الملف بشهادة سامسونج بتاعتك وقت التثبيت، فمش محتاج توقّعه بنفسك.

## Install on LG / التثبيت على LG

1. Download `MakkaIPTV_LG_webOS.ipk` from the Releases page.
2. Sign the package with your own LG developer certificate.
3. Install it to the TV with the LG developer tools.

١. نزّل ملف `MakkaIPTV_LG_webOS.ipk` من صفحة الإصدارات.
٢. وقّع الملف بشهادة مطوّر LG بتاعتك.
٣. ثبّته على الشاشة بأدوات مطوّر LG.

## About the packages / عن الملفات

Both packages are unsigned. The `.wgt` is signed with your own Samsung certificate during installation through Apps2Samsung. The `.ipk` must be signed with your own LG developer certificate before installation.

الملفين مش موقّعين. ملف `.wgt` بيتوقّع بشهادة سامسونج بتاعتك وقت التثبيت من خلال Apps2Samsung. وملف `.ipk` لازم يتوقّع بشهادة مطوّر LG بتاعتك قبل التثبيت.

The app is an IPTV player. It does not include any channels or subscription, you add your own from the app.

التطبيق مشغّل IPTV بس، ومش جواه أي قنوات ولا اشتراك. إنت اللي بتضيف اشتراكك من جوه التطبيق.

## Reusing this app / إعادة الاستخدام

If you build from this app for your own service, use your own Telegram bot token instead of the one included here.

لو هتبني من التطبيق ده لخدمتك، استخدم توكن بوت تيليجرام بتاعك إنت، مش اللي جوه الملف.
