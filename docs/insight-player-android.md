# Insight Player (Android) v1.2.0 — الدليل الكامل / User Guide

**الإصدار:** `1.2.0` · **الحجم:** `1.52 MiB` (`1,594,930` bytes) · **أقل نظام:** `Android 8.0+ (API 26)`

---

## القسم العربي

### نظرة عامة
**Insight Player (Android)** مشغل فيديو وصوت محلي بالكامل بدون إنترنت، مصمم للاستماع عبر سماعات الرأس وتشغيل مكتبة الوسائط على جهازك بخصوصية تامة ودون أي تتبع أو إذن `INTERNET`.

### المزايا الرئيسية وخطوات الاستخدام
1. **تشغيل المكتبة المحلية:** عند التشغيل الأول، امنح إذن الوصول إلى الصوت والفيديو (`READ_MEDIA_AUDIO` / `READ_MEDIA_VIDEO`) لعرض ملفاتك المحلية مصنفة في تبويبي الفيديو والصوت.
2. **محرك الصوت المكاني 8D والمعادل:** من شاشة المشغل، افتح قائمة المؤثرات لتفعيل الدوران المكاني 8D، وضبط المعادل الصوتي، ومضخم الصوت.
3. **الترجمات العربية التلقائية:** يكتشف التطبيق تلقائيًا ملفات `.srt` و`.vtt` و`.sub` المطابقة لاسم الفيديو بترميز `UTF-8` أو `Windows-1256` العربي.
4. **نافذة داخل نافذة (PiP) واستخراج الصوت:** شغّل الفيديو في نافذة عائمة أو استخرج المسار الصوتي من الفيديو المحلي واحفظه.

### الأذونات وأسبابها
- `READ_MEDIA_AUDIO` / `READ_MEDIA_VIDEO`: قراءة ملفات الصوت والفيديو المخزنة محليًا.
- `FOREGROUND_SERVICE_MEDIA_PLAYBACK` و`WAKE_LOCK`: استمرار التشغيل في الخلفية مع إشعار التحكم.
- `MODIFY_AUDIO_SETTINGS` و`BLUETOOTH_CONNECT`: تطبيق المؤثرات الصوتية والتوجيه لسماعات البلوتوث.

### حدود الإصدار والأسئلة الشائعة
- **هل يدعم جميع الصيغ؟** يعتمد دعم الترميزات على محرك `MediaPlayer` ومفككات الترميز المتوفرة في نظام أندرويد على جهازك.
- **الدعم:** [info@insight-ye.com](mailto:info@insight-ye.com) · [صفحة التطبيق](https://software.insight-ye.com/ar/android/insight-player-android)

---

## English Section

### Overview
**Insight Player (Android)** is an offline-first local video and audio player with zero `INTERNET` permission in `AndroidManifest.xml`.

### Key Features & Quick Start
1. Grant local media access (`READ_MEDIA_AUDIO` / `READ_MEDIA_VIDEO`) to browse your local audio and video library.
2. Use the player controls to toggle **8D spatial audio**, **Equalizer**, **Volume Booster**, and **Sleep Timer**.
3. Place `.srt`, `.vtt`, or `.sub` files next to your video for automatic subtitle loading (UTF-8 & Windows-1256 Arabic).
4. Use Picture-in-Picture (`PiP`), background playback, Bluetooth routing, and local audio extraction.

### Limits & Support
- Codec support depends on Android `MediaPlayer` and device hardware decoders.
- **Support:** [info@insight-ye.com](mailto:info@insight-ye.com) · [Product Page](https://software.insight-ye.com/android/insight-player-android)
