# 🏋️ متتبع التمارين - تثبيت مباشر على الآيفون

## الطريقة السريعة (بدون ماك)

### الخطوة 1: بناء التطبيق سحابياً
1. حمل برنامج [Git for Windows](https://git-scm.com/download/win)
2. افتح CMD وشغّل:
   ```bash
   git init
   cd "C:\Users\pc\Documents\New OpenCode Project\workout-ios"
   git add .
   git commit -m "workout app"
   ```
3. سجّل حساب مجاني في [GitHub.com](https://github.com)
4. اسوي repo جديد اسمه `workout-app`
5. شغّل:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/workout-app.git
   git push -u origin main
   ```
6. روح لصفحة المشروع في GitHub → تبو **Actions** → بيبدأ البناء تلقائياً
7. بعد 10-15 دقيقة، اضغط على أحدث Build → حمل ملف **workout-tracker-ipa**

### الخطوة 2: تثبيت AltServer على الكمبيوتر
1. حمل [AltServer](https://altstore.io/) وثبّته
2. حمل [AltStore](https://altstore.io/) على الآيفون منSAME صفحة التنزيل
3. وصّل الآيفون بالكابل
4. من AltServer على الكمبيوتر: اختر **Install AltStore** → اختر جهازك
5. على الآيفون: روح **الإعدادات → عام → إدارة الجهاز** → وثّق التطبيق

### الخطوة 3: تثبيت التطبيق
1. افتح AltStore على الآيفون
2. اضغط **+** من أعلى يسار
3. اختر ملف الـ IPA اللي حملته من GitHub
4. بيتنصّب على جهازك!

> **ملاحظة:** مع حساب Apple المجاني، التطبيق ينتهي بعد 7 أيام. لازم تعيد التثبيت كل أسبوع.
> مع حساب Developer ($99/سنة)، يفضل سنة كاملة.

---

## لو عندك ماك

```bash
cd workout-ios
npm install
sudo gem install cocoapods
npx cap sync ios
npx cap open ios
```
من Xcode: اختر جهازك → **Run** ▶️

---

## الأيقونة
حط صورة `AppIcon-512@2x.png` (1024x1024) في:
```
ios/App/App/Assets.xcassets/AppIcon.appiconset/
```
