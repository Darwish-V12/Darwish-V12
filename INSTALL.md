# خطوات التركيب على GitHub — بالترتيب

## 1) ارفع الصور الجديدة
افتح ريبو البروفايل: https://github.com/Darwish-V12/Darwish-V12

اضغط **Add file → Upload files** وارفع الملفات دي كلها:

| الملف | ملاحظة |
|---|---|
| `banner.svg` | هيستبدل القديم — وصلنا IoT من اسمه |
| `whoami.svg` | جديد — كارت التيرمينال |
| `card-gdzero.svg` | جديد |
| `card-regression.svg` | جديد |
| `card-tictactoe.svg` | جديد |
| `card-eda.svg` | جديد |
| `card-stocks.svg` | جديد |

## 2) حدّث الـ README
افتح `README.md` → **Edit (القلم)** → امسح كل المحتوى القديم → الصق محتوى ملف `README.md` الجديد كله → **Commit changes**.

## 3) اختياري — السنيك
بعد التحديث السنيك مش هيظهر في البروفايل، لكن الورك فلو بتاعه لسه شغال في الخلفية مرة كل أسبوع.
لو عايز توقفه نهائيًا: من نفس الريبو، افتح `.github/workflows/snake.yml` → اضغط على الـ **…** فوق يمين الملف → **Delete file** → Commit.

## 4) الـ Pinned Repositories
تأكد إن الـ 5 مشاريع معلّقة من **Customize your pins** — نفس الترتيب اللي في الكروت:
GDZero · gradient-zero-superstore-regression · TicTacToe-CPP · superstore-eda · Tech-Stocks-Dashboard

## 5) اتأكد إن اللي ظهر مظبوط
افتح https://github.com/Darwish-V12 وشوف:
- البنر والتيرمينال ظاهرين
- الكروت الخمسة في مكانهم
- زرار الإيميل بيفتح البريد فعلاً (اتصلح — كان بايظ من غير `mailto:`)
- مفيش أي ذكر لـ ESP32 في الصفحة كلها

---
أي تعديل عايزه (ألوان، نصوص، ترتيب) — قول وأنا أظبطه وأبعتلك الملف تاني.
