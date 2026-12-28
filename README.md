# سهرة (Sahra)

[English](#english) | [العربية](#arabic)

<a id="english"></a>

Sahra is an IPTV player with a liquid glass interface in Arabic and English, for Samsung TV, LG TV, Android, Windows and macOS.

> Sahra is only a player. It does not include or provide any channels, movies, series or subscriptions. Use it with accounts and content you have the right to access.

## Features

- Live TV, movies and series
- Xtream accounts, playlist (M3U) links and Jellyfin servers (movies and series only)
- Up to 5 user profiles, each with its own name, color, watch history and selected account
- Continue watching
- Previous and next episode buttons
- "All movies" category and search
- Subscription expiry date (Xtream accounts)
- Arabic and English interface
- Text colors, themes, backgrounds and button styles

## Downloads

| Platform | File | Requirements |
|---|---|---|
| Samsung TV (Tizen) | `Sahra.wgt` | Must be signed with your own Samsung certificate |
| LG TV (webOS) | `com.sahra.iptv_2.4.0_all.ipk` | Aimed at 2018 models or newer, Developer Mode |
| Android / Android TV | `Sahra.apk` | Android 7 or newer |
| Windows | `Sahra-Windows.zip` | 64-bit Windows |
| Mac (M1 or newer) | `Sahra-Mac-Apple-Silicon.zip` | Apple silicon |
| Mac (Intel) | `Sahra-Mac-Intel.zip` | Intel processor |

## Installation

### Samsung TV
1. Turn on Developer Mode on the TV and enter your computer's IP address.
2. Sign `Sahra.wgt` with your certificate in Tizen Studio.
3. Install it on the TV from Tizen Studio.

### LG TV
1. Install **Developer Mode** from the LG Content Store, sign in, and turn on Dev Mode and Key Server.
2. On your computer:
   ```bash
   npm install -g @webos-tools/cli
   ares-setup-device
   ares-novacom --device tv --getkey
   ares-install --device tv com.sahra.iptv_2.4.0_all.ipk
   ```
   Replace `tv` with the device name you chose. Extend the Developer Mode session before it expires, or the app will be removed.

### Android
Open `Sahra.apk` on your device and allow installing from unknown sources.

### Windows
Extract the whole zip and run `Sahra.exe`. If SmartScreen appears, click **More info**, then **Run anyway**.

### Mac
Unzip and move `Sahra.app` to Applications. The app is not notarized by Apple. If macOS blocks it, run:

```bash
xattr -cr /Applications/Sahra.app
codesign --force --deep --sign - /Applications/Sahra.app
open /Applications/Sahra.app
```

## Getting started

1. Create a user.
2. Choose a server type and enter your details.
3. Pick Live TV, Movies or Series.

## Controls

| Action | TV remote | Computer | Touch |
|---|---|---|---|
| Move | Arrows | Arrows or mouse wheel | Swipe |
| Select | OK | Enter or click | Tap |
| Back | Back / Return | Esc, Backspace or right-click | Android Back |
| Play / pause | Play / Pause | Space | Tap the video |
| Change channel | CH + / − | Page Up / Page Down | |

Full screen: **F11** on Windows, **Control+Command+F** on Mac.

## Known limitations

- Some video or audio formats (such as HEVC or AC3) may not play on every device.
- Previous and next episode work within one season, when the episode is opened from its series.
- The phone version uses the TV layout scaled down.
- Testing on real devices is still limited. Please open an issue if something does not work, and remove your server address and password from screenshots and logs.

---

<a id="arabic"></a>
<div dir="rtl">

## العربية

سهرة مشغّل IPTV بواجهة زجاج سائل بالعربي والإنجليزي، لتلفزيون سامسونج وتلفزيون LG وأندرويد وويندوز وماك.

> سهرة مشغّل فقط. لا يحتوي على أي قنوات أو أفلام أو مسلسلات أو اشتراكات ولا يوفرها. استخدمه مع الحسابات والمحتوى اللي من حقك تستخدمه.

### المميزات

- بث مباشر وأفلام ومسلسلات
- حسابات إكستريم وروابط قنوات (M3U) وسيرفرات جيليفين (أفلام ومسلسلات فقط)
- حتى 5 مستخدمين، لكل واحد اسمه ولونه وسجل مشاهدته وحسابه المختار
- متابعة المشاهدة
- زراير الحلقة السابقة والتالية
- تصنيف «كل الأفلام» والبحث
- تاريخ انتهاء الاشتراك (حسابات إكستريم)
- واجهة عربي وإنجليزي
- ألوان خط وثيمات وخلفيات وأشكال أزرار

### ملفات التحميل

| الجهاز | الملف | المطلوب |
|---|---|---|
| تلفزيون سامسونج (Tizen) | `Sahra.wgt` | لازم توقّعه بشهادة سامسونج بتاعتك |
| تلفزيون LG (webOS) | `com.sahra.iptv_2.4.0_all.ipk` | موديلات 2018 أو أحدث، ووضع المطوّر |
| أندرويد و Android TV | `Sahra.apk` | أندرويد 7 أو أحدث |
| ويندوز | `Sahra-Windows.zip` | ويندوز 64 بت |
| ماك M1 أو أحدث | `Sahra-Mac-Apple-Silicon.zip` | معالج Apple |
| ماك إنتل | `Sahra-Mac-Intel.zip` | معالج Intel |

### التثبيت

**تلفزيون سامسونج**

1. شغّل وضع المطوّر (Developer Mode) على التلفزيون واكتب عنوان IP للكمبيوتر.
2. وقّع ملف `Sahra.wgt` بشهادتك في Tizen Studio.
3. ثبّته على التلفزيون من Tizen Studio.

**تلفزيون LG**

1. نزّل تطبيق **Developer Mode** من متجر LG، وسجّل دخول، وشغّل Dev Mode و Key Server.
2. على الكمبيوتر نفّذ الأوامر الموجودة في [قسم LG بالإنجليزي](#lg-tv).
3. جدّد جلسة وضع المطوّر قبل ما تنتهي، وإلا التطبيق هيتمسح.

**أندرويد:** افتح `Sahra.apk` على الجهاز واسمح بالتثبيت من مصادر غير معروفة.

**ويندوز:** فك ضغط الملف كله وشغّل `Sahra.exe`. لو ظهرت رسالة SmartScreen اضغط **More info** وبعدين **Run anyway**.

**ماك:** فك الضغط وانقل `Sahra.app` إلى Applications. التطبيق غير موثّق من Apple، ولو النظام منعه نفّذ الأوامر الموجودة في [قسم Mac بالإنجليزي](#mac).

### البداية

1. أضف مستخدم.
2. اختار نوع السيرفر واكتب بياناتك.
3. اختار البث المباشر أو الأفلام أو المسلسلات.

### التحكم

| الأمر | ريموت التلفزيون | الكمبيوتر | اللمس |
|---|---|---|---|
| التحرك | الأسهم | الأسهم أو عجلة الماوس | السحب |
| الاختيار | OK | Enter أو ضغطة | لمسة |
| الرجوع | Back / Return | Esc أو Backspace أو الزر اليمين | زر رجوع أندرويد |
| تشغيل / إيقاف | Play / Pause | مسطرة المسافة | لمسة على الفيديو |
| تغيير القناة | CH + / − | Page Up / Page Down | |

ملء الشاشة: **F11** على ويندوز، و **Control+Command+F** على ماك.

### قيود معروفة

- بعض صيغ الفيديو أو الصوت (زي HEVC أو AC3) ممكن ما تشتغلش على كل الأجهزة.
- الحلقة السابقة والتالية بتشتغل داخل الموسم الواحد، لما تفتح الحلقة من صفحة المسلسل.
- نسخة الموبايل هي نفس تصميم التلفزيون بحجم أصغر.
- التجربة على الأجهزة الحقيقية لسه محدودة. لو في حاجة مش شغالة افتح Issue، وامسح عنوان السيرفر وكلمة السر من الصور والسجلات.

</div>
