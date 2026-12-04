# البناء التلقائي على GitHub — AMIR SAT

## ما الذي يفعله البناء؟
- يعمل على Windows Server 2022 runner في GitHub Actions.
- يبني مشروع WPF بإعداد `Release | x64` باستخدام MSBuild.
- ينزّل FFmpeg Essentials لويندوز x64 وFFprobe من Gyan.dev.
- يتحقق من SHA-256 باستخدام ملف التحقق الرسمي المطابق للأرشيف.
- يضع `ffmpeg.exe` و`ffprobe.exe` داخل مجلد `ffmpeg` بجوار `AmirSat.exe`.
- يرفع مجلد البرنامج الناتج كـ Artifact باسم `AMIR-SAT-Windows10-x64`.

## طريقة الاستخدام
1. ارفع محتويات هذا المجلد إلى مستودع GitHub، مع الاحتفاظ بمجلد `.github` المخفي.
2. افتح تبويب **Actions** في المستودع.
3. اختر **Build AMIR SAT (Windows x64)**.
4. اضغط **Run workflow** وانتظر انتهاء المهمة.
5. عند نجاح البناء، افتح صفحة تشغيل الـ workflow ونزّل Artifact باسم `AMIR-SAT-Windows10-x64`.

يمكن تشغيل البناء تلقائيًا أيضًا عند Push إلى فرع `main` أو `master`.

## متطلبات وملاحظات
- المشروع يستهدف .NET Framework 4.8 وWPF، والبناء مضبوط على x64.
- جهاز التشغيل يحتاج .NET Framework 4.8 مثبتًا.
- FFmpeg Essentials من Gyan.dev؛ يتم التحقق من الملف قبل فكّه. راجع ملفات الترخيص المرفقة قبل إعادة توزيع البرنامج.
- نجاح GitHub Actions في البناء لا يغني عن تجربة البرنامج على جهاز Windows 10 الفعلي، خصوصًا أجهزة HDMI وكروت NVIDIA/Intel/AMD والبث UDP.
- هذا الملف لا يحتوي على EXE مبني مسبقًا؛ الـ EXE يتم إنشاؤه داخل GitHub Actions.
