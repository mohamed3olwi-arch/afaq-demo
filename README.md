# نظامي — أفق الخليج للتخليص الجمركي والنقل البري

صفحة واحدة (`index.html`) فيها النظام كامل: لوحة تحكم، شحنات، ملف شحنة (بيانات ومستندات ومصاريف وحركة)، فواتير، تحصيل، أسطول ورحلات، عملاء وكشف حساب، ومستخدمين وصلاحيات.
عربي RTL بهوية نظامي، ومفيش أي ملفات تانية مطلوبة — CSS وJS جوه الملف نفسه.

البيانات بتتحفظ في المتصفح نفسه (localStorage): أول فتح بيحمّل بيانات البذرة، وأي إضافة مصروف أو فاتورة أو سداد بتفضل محفوظة على نفس الجهاز حتى بعد refresh.

## خطوتين للرفع على GitHub Pages

1. افتح `github.com/new` → اسم الريبو `afaq-demo` → **Public** → **Create repository** → **Add file → Upload files** → اختار `index.html` → **Commit changes**.
   (من أي جهاز بالأوامر: `git init && git add . && git commit -m "Afaq demo" && git branch -M main && git remote add origin https://github.com/mohamed3olwi-arch/afaq-demo.git && git push -u origin main`)

2. **Settings → Pages** → Source: **Deploy from a branch** → Branch: **main** / **(root)** → **Save**.

اللينك بعد دقيقة: `https://mohamed3olwi-arch.github.io/afaq-demo/`

## ملاحظات

- البيانات محفوظة في متصفح الجهاز اللي بيفتح الصفحة. جهاز تاني (أو متصفح تاني) بيبدأ من بيانات البذرة.
- لإرجاع البيانات الأصلية: من إعدادات المتصفح امسح بيانات الموقع، أو من Console نفّذ
  `localStorage.removeItem('afaq_demo_db_v1')` ثم أعد تحميل الصفحة.
- المستندات المرفوعة بتتحفظ كصورة داخل بيانات الصفحة (مناسبة للعرض)، ولو الصورة كبيرة جدًا
  ممكن تملأ مساحة التخزين — النظام هيقولك لو حصل ده.
