بناء البرنامج على GitHub
========================

1) ارفع محتويات مجلد ZYAD_GROUP_AMIR_SAT_V1 إلى مستودع GitHub.
2) تأكد أن مجلد .github موجود في جذر المستودع.
3) افتح Actions.
4) اختر Build AMIR SAT (Windows x64).
5) اضغط Run workflow.
6) بعد نجاح البناء، افتح تفاصيل التشغيل ونزّل Artifact باسم:
   AMIR-SAT-Windows10-x64

ملف Artifact يحتوي على AmirSat.exe ومجلد ffmpeg الذي يضم ffmpeg.exe وffprobe.exe.
البناء ينفذ على Windows runner ويستخدم Release|x64.

إذا فشل البناء، افتح خطوة Build Release x64 أو Download and verify bundled FFmpeg
وانسخ رسالة الخطأ كاملة لإصلاحها.

ملاحظة: هذه حزمة المصدر وإعداد CI، وليست EXE مبنيًا مسبقًا. يجب اختبار البرنامج
على جهاز Windows 10 الفعلي قبل الاعتماد عليه للبث.
