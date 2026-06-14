# PrintLab — سایت خدمات پرینت سه‌بعدی

## ساختار فایل‌ها

```
print3d-site/
├── index.html      # صفحه اصلی
├── style.css       # استایل‌ها
├── main.js         # جاوااسکریپت
├── vercel.json     # تنظیمات Vercel
└── README.md
```

## راه‌اندازی روی GitHub + Vercel

### ۱. آپلود روی GitHub
```bash
git init
git add .
git commit -m "first commit"
git remote add origin https://github.com/YOUR_USERNAME/print3d-site.git
git push -u origin main
```

### ۲. دیپلوی با Vercel
1. به [vercel.com](https://vercel.com) برو و با GitHub لاگین کن
2. روی **"Add New Project"** کلیک کن
3. ریپوزیتوری `print3d-site` رو انتخاب کن
4. روی **"Deploy"** کلیک کن — تموم!

هر بار که روی GitHub `push` کنی، Vercel خودکار دیپلوی می‌کنه.

## شخصی‌سازی

در `index.html` این موارد رو ویرایش کن:
- نام برند (`PrintLab`) رو با نام خودت عوض کن
- اطلاعات تماس (ایمیل، اینستاگرام، تلگرام)
- قیمت‌ها و بازه‌های تحویل
- تصاویر گالری رو با تصاویر واقعی جایگزین کن

در `style.css`:
- رنگ اصلی: `:root` → `--accent: #6366f1` رو به رنگ برندت تغییر بده
