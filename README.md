# MoviesTV (Android TV)
1. Open the folder in Android Studio (it creates the Gradle wrapper), then Run on an Android TV device/emulator.
2. In the app choose "إضافة من الجوال", scan the QR with the phone camera (same Wi-Fi), then add a web-page link or a video link (mp4 / m3u8).
2b. On the phone page use "تصفح موقع": type any site/page URL, the TV loads it, you tick the movies (selection is kept across pages) and press "إضافة المحدد" to add them all at once.
3. Default list: app/src/main/assets/movies.json
4. Web-page links open in the built-in browser. Any video that starts playing inside the browser (direct links, <video> players, HLS/DASH streams, downloads) is opened in the Android default video player, separate from the browser. The built-in ExoPlayer is only a fallback when no video player app is installed.
5. In the browser, use «الماوس» to enable the visible pointer mode for a connected mouse, and use «السيرفرات» to display video/player links from the current page in a separate list without leaving the browser.
6. The browser includes a popup/ad blocker enabled by default. It rejects new popup windows, blocks common advertising networks and ad paths, and can be turned off from «مانع الإعلانات: تشغيل» when a site needs it. Video URLs are kept allowed.
5. Use "التحديثات" to read `update.json`, download the APK with Android Download Manager, and open the system installer.

5. YouTube links (watch / shorts / youtu.be) open in the YouTube app; if it is not installed they load in the built-in browser.
6. "تنظيف المساحة" clears image/web caches, web data and old update APKs (the movie list is kept). Web cache is also cleared when the browser closes, and the poster cache is capped at 50 MB.

## Publishing updates

Push the code, then create a tag (`git tag v1.2 && git push origin v1.2`). GitHub Actions builds the APK and attaches it to a release, which is what `update.json` points to.

The app checks `https://raw.githubusercontent.com/e30cc/MoviesTV/main/update.json`.
Update that file for every release, for example:

```json
{
  "versionCode": 3,
  "versionName": "1.2",
  "apkUrl": "https://github.com/e30cc/MoviesTV/releases/latest/download/app-debug.apk",
  "notes": "وصف مختصر للتحديث"
}
```


## New browser features

- The browser has a stronger popup/ad blocker enabled by default. It blocks popup windows, known ad networks, ad paths, and removes common popup overlays from the page.
- Wireless mouse support handles native pointer movement, primary/secondary clicks through WebView, wheel scrolling, back/forward side buttons, and common mouse key events.
- «تحليل الموقع» opens a separate screen that detects episode links, next-episode/page links, video servers, and lets the user open each result.


## Phone screen mirroring

- From the TV home screen choose «عكس شاشة الجوال».
- Scan the session QR code with the phone.
- Press «مشاركة شاشة الجوال» and approve screen capture.
- The TV receives the stream through WebRTC over the local Wi‑Fi network.
- Some phone browsers require an HTTPS secure context for `getDisplayMedia`; the mirror page displays a clear warning when the browser blocks screen capture over the local HTTP address.


## Neon UI

The Android TV interface now uses a dark blue/purple neon theme, focused cyan borders for remote and mouse navigation, redesigned movie cards, glowing buttons, and a scrollable action bar on the home screen.


## Search, favorites and resume

- The home screen includes live search and category filters for movies, series, favorites, and watch-later items.
- Movie cards include favorite and watch-later controls.
- The built-in fallback player saves playback position locally and resumes from the last position when the same title is opened again.
- Existing movie JSON and saved user links remain compatible; new metadata is stored separately in local preferences.


## Phone and Android TV responsive support

- The app can now appear in both Android TV and phone launchers; Leanback is optional rather than required.
- The movie grid chooses 2, 3, 4, or 5 columns based on the available screen width.
- Phone and TV use separate dimension qualifiers for card height, margins, and screen padding.
- The browser toolbar is horizontally scrollable on small screens, while TV remote navigation remains available.
- Search and analysis fields use resize-aware keyboard behavior on phones.

## Settings and IPTV

- «الإعدادات» تتيح اختيار المشغل الخارجي أو المشغل الداخلي Media3، التشغيل التلقائي، استكمال المشاهدة، مدة التقديم والتأخير، الجودة القصوى، نسبة العرض، وحجم الترجمة.
- يمكن حفظ رابط قائمة M3U/M3U8 ورابط دليل البرامج EPG بصيغة XMLTV، ثم استيراد القنوات إلى مكتبة التطبيق.
- يدعم التطبيق استيراد القنوات المباشرة من Xtream Codes API عبر عنوان السيرفر واسم المستخدم وكلمة المرور، مع منع التكرار حسب رابط القناة.
- تعمل الإعدادات على الهاتف وAndroid TV، وتُحفظ محليًا باستخدام SharedPreferences.
