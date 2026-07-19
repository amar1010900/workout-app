# 🏋️ متتبع التمارين - Workout Tracker

تطبيق لتتبع التمارين والعدات والمجموعات.

## طريقة التثبيت

### Option 1: تثبيت مباشر (بدون ماك) ⭐
شوف ملف [SIDELoad.md](SIDELoad.md) للخطوات الكاملة.

باختصار:
1. ارفع المشروع على GitHub
2. GitHub Actions بيبني لك الـ IPA سحابياً
3. حمّل ملف الـ IPA
4. ثبّته بجهازك عبر AltStore

### Option 2: بناء على Mac
شوف الخطوات أدناه.

### Option 3: تطبيق سطح مكتب (Windows)
شوف مجلد `workout-app/dist/` لملف التثبيت.

---

## بناء على Mac

### المتطلبات
- **Mac** مع **macOS Ventura** أو أحدث
- **Xcode 15+** (من App Store)
- **Node.js 18+**

### الخطوات
```bash
# تثبيت الأدوات
sudo gem install cocoapods
npm install -g @capacitor/cli

# بناء المشروع
cd workout-ios
npm install
npx cap sync ios
npx cap open ios
```

من Xcode:
1. غيّر **Bundle Identifier** لشيء فريد
2. اختر **Team** (حسابك Developer)
3. اختر جهاز iPhone
4. اضغط **Run** ▶️

### رفعه للمتجر
1. **Product → Archive**
2. **Distribute App → App Store Connect**
3. كمّل من [App Store Connect](https://appstoreconnect.apple.com)

### أيقونة التطبيق
حط صورة 1024x1024 في:
```
ios/App/App/Assets.xcassets/AppIcon.appiconset/AppIcon-512@2x.png
```

---

## ملاحظات
- التطبيق يحفظ البيانات محلياً فقط (localStorage)
- يدعم Dark Mode تلقائياً
- يشتغل أوفلاين
- مع حساب Apple المجاني: ينتهي بعد 7 أيام (تعيد التثبيت)
- مع حساب Developer ($99/سنة): يفضل سنة
