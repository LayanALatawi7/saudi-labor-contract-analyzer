# 🚀 دليل الرفع على GitHub ونشر الموقع

## الخطوة 1️⃣: إنشاء Repository على GitHub

### من الموقع:
1. اذهب إلى [github.com](https://github.com)
2. اضغط على **"New repository"** (أو الزر الأخضر)
3. اسم الـ Repository: `saudi-labor-contract-analyzer`
4. الوصف: `محلل عقود العمل السعودي بالذكاء الاصطناعي`
5. اختر **Public** (عام) أو **Private** (خاص)
6. ✅ ضع علامة على "Add a README file"
7. اختر License: **MIT License**
8. اضغط **"Create repository"**

---

## الخطوة 2️⃣: رفع الملفات

### الطريقة الأولى: من الموقع مباشرة (سهلة)

1. في صفحة الـ Repository، اضغط **"Add file"** → **"Upload files"**
2. اسحب كل الملفات:
   - `index.html`
   - `saudi-labor-law-database.json`
   - `README.md`
   - `LICENSE`
   - `.gitignore`
3. اكتب رسالة Commit: `Initial commit - Saudi Labor Contract Analyzer`
4. اضغط **"Commit changes"**

### الطريقة الثانية: من Terminal (متقدمة)

```bash
# 1. انشئ مجلد جديد
mkdir saudi-labor-contract-analyzer
cd saudi-labor-contract-analyzer

# 2. ابدأ git
git init

# 3. انسخ جميع الملفات للمجلد

# 4. أضف الملفات
git add .

# 5. أول commit
git commit -m "Initial commit - Saudi Labor Contract Analyzer"

# 6. اربط بـ GitHub (غيّر username)
git remote add origin https://github.com/YOUR-USERNAME/saudi-labor-contract-analyzer.git

# 7. ارفع الملفات
git branch -M main
git push -u origin main
```

---

## الخطوة 3️⃣: تفعيل GitHub Pages (نشر الموقع مجاناً!)

### لنشر الموقع على الإنترنت:

1. في صفحة الـ Repository، اذهب إلى **"Settings"** (الإعدادات)
2. من القائمة اليسرى، اختر **"Pages"**
3. في قسم **"Source"**:
   - Branch: اختر `main`
   - Folder: اختر `/ (root)`
4. اضغط **"Save"**
5. انتظر دقيقة واحدة
6. 🎉 **موقعك الآن مباشر على:**
   ```
   https://YOUR-USERNAME.github.io/saudi-labor-contract-analyzer/
   ```

---

## الخطوة 4️⃣: إضافة API Key (اختياري - للتحليل الحقيقي)

⚠️ **مهم جداً**: لا ترفع API Key مباشرة على GitHub العام!

### الحل الآمن:

#### أ) للتطوير المحلي:
1. أنشئ ملف `config.js`:
```javascript
const CONFIG = {
    ANTHROPIC_API_KEY: 'your-api-key-here'
};
```

2. أضف `config.js` في `.gitignore`

3. في `index.html`، استخدم:
```javascript
headers: {
    'x-api-key': CONFIG.ANTHROPIC_API_KEY
}
```

#### ب) للنشر على Netlify/Vercel:
استخدم Environment Variables:
- في Netlify: **Site settings** → **Environment variables**
- أضف: `ANTHROPIC_API_KEY = your-key`

---

## الخطوة 5️⃣: تحديثات مستقبلية

### لتحديث الموقع بعد التعديل:

```bash
# 1. تعديل الملفات

# 2. إضافة التغييرات
git add .

# 3. Commit
git commit -m "وصف التحديث"

# 4. رفع التحديث
git push
```

### أو من الموقع:
- اذهب للملف في GitHub
- اضغط على أيقونة القلم (Edit)
- عدّل الملف
- اضغط **"Commit changes"**

---

## 📌 نصائح مهمة

### ✅ افعل:
- ✅ استخدم أسماء واضحة للـ commits
- ✅ اكتب README شامل
- ✅ أضف `.gitignore`
- ✅ استخدم MIT License
- ✅ اختبر الموقع قبل النشر

### ❌ لا تفعل:
- ❌ لا ترفع API Keys
- ❌ لا ترفع ملفات شخصية
- ❌ لا تنسخ كود بدون فهم
- ❌ لا تنسى التحديثات

---

## 🎯 خيارات استضافة أخرى (غير GitHub Pages)

### 1. **Netlify** (سهل جداً)
```bash
# طريقة Drag & Drop
1. اذهب إلى netlify.com
2. اسحب مجلد المشروع
3. خلاص! موقعك جاهز في 10 ثواني
```

### 2. **Vercel**
```bash
npm i -g vercel
vercel
```

### 3. **Cloudflare Pages**
- ربط مباشر مع GitHub
- مجاني تماماً
- سريع جداً

---

## 🔧 حل المشاكل الشائعة

### المشكلة: "404 - Page not found"
**الحل**: تأكد أن الملف الرئيسي اسمه `index.html`

### المشكلة: "الموقع لا يتحدث"
**الحل**: 
1. افتح Developer Console (F12)
2. شوف إذا في أخطاء
3. تأكد من تفعيل GitHub Pages

### المشكلة: "API لا يشتغل"
**الحل**: تذكر - GitHub Pages لا يدعم Server-side code
- لازم تستخدم Netlify أو Vercel
- أو أضف Backend منفصل

---

## 📞 مساعدة إضافية

- **GitHub Docs**: [docs.github.com](https://docs.github.com)
- **GitHub Pages**: [pages.github.com](https://pages.github.com)
- **Git Tutorial**: [git-scm.com/book](https://git-scm.com/book/en/v2)

---

**نجاحك مهم! إذا واجهت أي مشكلة، افتح Issue في الـ Repository** 🚀
