# أتوبيس كومبليت 3.2 — مصدر البناء المرجعي

## إيه ده؟
المشروع الكامل المفكوك بـapktool 2.11.1 (smali + resources + manifest + assets). المصدر الأصلي
(Kotlin) ضاع مع بيئة البناء القديمة، فده بقى المصدر المرجعي الوحيد للمشروع.

- package: `com.atobis.komplit`
- versionCode: **20**
- versionName: **3.2**
- minSdk 24 / targetSdk 34

## تاريخ التعديلات

### 3.2 (versionCode 20) — الإصلاح الجذري لتصفير حالة الإرسال
المشكلة: في الأونلاين (host) وبعد أول جولة، اللاعب اللي عمل submit بيتقفل عليه:
شاشة «مستنيين الباقي» والمدخلات مقفولة رغم إن المؤقت شغال والجولة جديدة.

السبب الجذري: في `GameActivity.render()` كان التصفير معلّق على
`this.state.getRound() != s.getRound()`، و`GameState` هو نفس الأوبجكت اللي GameCore
بيعمل له mutate ويبعته في كل emit — فالشرط بيقارن الأوبجكت بنفسه وبيبقى false دايمًا.
نفس المشكلة كانت في مقارنة الـphase (`if (phase != s.getPhase())`) اللي كانت كمان dead code.

الإصلاح في `smali/com/atobis/komplit/ui/GameActivity.smali`:
1. حقول جديدة: `lastRound:I`، `lastTurn:I`، `prevPhase:Lcom/atobis/komplit/core/Phase;`
2. في `render()`: لو `lastRound != s.getRound()` أو `lastTurn != s.getInputTurn()` →
   تحديث الحقلين + `localSubmitted = false` + `sentCollectFor = -1`.
3. في نهاية `render()`: مقارنة الـphase بقت مع `prevPhase` (enum identity) بدل `this.state`،
   وبتحدّث `prevPhase` — يعني `submittedRound`/`lastCountdown`/`lastTickSecond` بيتصفروا فعلاً
   مع كل دخول في ROUND، و`Sfx.ok()` بيتشغل عند SCORING زي ما كان مقصود.
4. شيل ترقيعة 3.0 (`if (MODE_LOCAL) z = false;`) — مبقى ليها لازمة، والتصفير الحقيقي بيغطي
   الفردي والتبادل على موبايل واحد والأونلاين host/guest.

نتيجة جانبية مفيدة: في التبادل المحلي، لو وقت اللاعب التاني خلص بقى فيه إرسال تلقائي
(كان معطّل قبل كده بسبب نفس الـdead reset).

### 3.1 (versionCode 19)
1. **نص كود الغرفة:** `res/layout/activity_lobby.xml` — كان «هيطلعلك كود من ٦ حروف…»
   وبقى «هيطلعلك كود من ٤ أرقام…» (الكود فعلاً 4 أرقام: `DIGITS="0123456789"`، `maxLength=4`،
   `inputType=number`، ورسالة التحقق في LobbyActivity «الكود ٤ أرقام بالظبط»).
2. **شيل الإعلانات بالكامل:**
   - اتمسح البانر من `GameActivity.buildInputs` (كان بيضيف `Ads.banner` تحت خانات الإدخال).
   - اتمسح البانر من `GameActivity.renderLobby` (كان بيضيفه آخر شاشة اللوبي).
   - اتمسح البانر من `MainActivity.onCreate` (كان بيملا `adBanner` في `activity_main.xml`).
   - اتمسح الإنترستيشن من `GameActivity$renderScoring$5.invoke()`: بقى بينادي
     `GameActivity$renderScoring$5$1.invoke()` (اللي بينادي `core.nextRound()`) على طول،
     من غير أي مدة انتظار أو ضغطة إغلاق.
   - اتمسح الباكدج `com/atobis/komplit/ads/` كله (Ads.smali + الأوبجكتات الداخلية).
   - **ملاحظة:** حاوية `adBanner` (LinearLayout فاضية) لسه موجودة في `activity_main.xml`
     لأن `ActivityMainBinding` بيعمل `findViewById` لها وبيرمي استثناء لو مش موجودة.
     هي فاضية بارتفاع 0، مش ظاهرة، ومش بيتحط فيها أي حاجة.

### 3.0 (versionCode 18)
إصلاح باج الجولة التانية في اللعب الفردي: في `GameActivity.renderRound` اتضاف
`if (Intrinsics.areEqual(this.mode, MODE_LOCAL)) z = false;` — شاشة «مستنيين الباقي»
بقت بتظهر في وضع الأونلاين (host/guest) بس.

## البناء
محتاج: JDK 11+، apktool 2.11.1، Android build-tools (zipalign + apksigner).

```sh
java -jar apktool.jar b . -o unsigned.apk
zipalign -p -f 4 unsigned.apk aligned.apk
apksigner sign --ks atobis-release.jks --ks-key-alias atobis \
  --ks-pass pass:<PASSWORD> --key-pass pass:<PASSWORD> \
  --v2-signing-enabled true --v3-signing-enabled true --out AtobisKomplit-3.2.apk aligned.apk
apksigner verify --verbose AtobisKomplit-3.2.apk
```

أو استخدم `build.sh` جوه نفس المجلد.

## مفتاح التوقيع
`atobis-release.jks` (alias: `atobis`) — نفس المفتاح اللي اتوقّعت بيه 3.0 و3.1، وده اللي بيخلي
التحديث من جوه اللعبة يشتغل فوق 3.0 من غير إزالة.
بصمة الشهادة SHA-256:
`46b2db6905a0fb1bf7f643ec8a7aa7d9d2c843837b6674226df921bfe340e690`

**لازم يتحفظ المفتاح وكلمة سره مع بعض في كل الإصدارات الجاية.** لو ضاعوا، كل تحديث
هيحتاج إزالة وتسطيب من الأول. المفتاح وكلمة سره مش جوه الـzip عن قصد.

## التحديث من جوه التطبيق
التطبيق بيقرأ `version.json` من GitHub (`androidman206/atobis-komplit`) ويقارن versionCode.
لازم يترفع 3.2 (APK + version.json بـ 20/3.2) عشان التحديث من جوه اللعبة يشتغل.
