# نشر fork متجر NRP على GitHub

الهدف: يصير عندك ريبو خاص بـ NRP تملكه، فيه النسخة المعدّلة، وتقدر تحدّثه ويبقى
باسم NRP دايمًا (ما يرجع للأصل).

## الخطوة الوحيدة اللي تحتاجها منك (٣٠ ثانية)
أنشئ ريبو فاضي على حسابك في GitHub:
1. ادخل https://github.com/new
2. الاسم: `nrp-store` (أو أي اسم).
3. خليه **Private**.
4. **لا** تضيف README ولا .gitignore ولا License (خليه فاضي تمامًا).
5. اضغط Create، وانسخ رابط الريبو (مثلاً `https://github.com/<حسابك>/nrp-store`).

## طريقتان بعدها

### الطريقة أ — أنا أدفعه لك
أرسل لي رابط الريبو، وأنا أربطه وأدفع النسخة عليه وأضبط الإصدار (release) عشان
المتجر يسحب منه. (يتطلب إن حساب GitHub مربوط بجلسة Claude؛ لو ما نفع، نسوي الطريقة ب).

### الطريقة ب — تدفعه بنفسك (من ملف السورس اللي أرسلته لك)
```
# فك ضغط nrp-mgu-store-source.zip في مجلد، وادخل عليه، ثم:
git init
git add -A
git commit -m "NRP Performance store (fork of mgu-store, GPL-3.0)"
git branch -M main
git remote add origin https://github.com/<حسابك>/nrp-store.git
git push -u origin main
```

## بعد النشر (الخطوة الجاية)
نسوي **release** في الريبو عشان المتجر يقدر يضيفه كمصدر ويحدّث منه. أنا أجهّز لك
هالجزء (التغليف والنشر عبر `release/release.js`) بعد ما يصير الريبو موجود.
