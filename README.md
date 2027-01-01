# منصة دكتور علاء علي — عرض المشروع

منصة تعليمية عربية (RTL) لشرح الفيزياء والأحياء لطلاب الثانوية العامة، مبنية ومشتغّلة فعليًا على الإنترنت، ومصمّمة للموبايل أولًا.

**الموقع الحالي:** https://dr-alaa-platform.pages.dev

## لمين المنصة

لطلاب الصف الثاني والثالث الثانوي (بكالوريا) اللي بيدرسوا فيزياء أو أحياء، وللمدرّس اللي عايز يبيع كورساته أونلاين ويستقبل فلوس ويشغّل محتواه من غير ما يحتاج مبرمج.

## بتعمل إيه

- **تسجيل طالب جديد** بالإيميل أو بحساب Google، واختيار الصف والشعبة (فيزياء / أحياء).
- **كورسات مقسّمة فصول ومحاضرات**، وكل كورس بيتفتح للطالب بعد تفعيل اشتراكه بس.
- **محاضرات فيديو** بتشتغل جوّه المنصة من يوتيوب (بدون إعلانات الطرف التالت)، مع مدة المحاضرة وترتيب الفصول.
- **دفع بفودافون كاش** مع تفعيل يدوي من لوحة التحكم: الطالب بيبعت إثبات التحويل، والأدمن بيراجع ويفعّل الكورس بضغطة.
- **لوحة تحكم للمدرّس**: إدارة الكورسات والفصول والمحاضرات، نشر وإخفاء وترتيب، مراجعة المدفوعات وتفعيل أو رفض الاشتراكات، وإدارة الطلبة — كله من الواجهة من غير SQL.
- **تطبيق قابل للتثبيت** (PWA): الطالب يضيف المنصة لشاشة موبايله وتفتح زي التطبيق.
- **إشعارات موبايل (Web Push)**: إشعار لما الكورس يتفعّل، وإشعار لما تنزل محاضرة جديدة في كورس الطالب — بفلتر على صف الطالب، وبدون رسائل تسويقية.
- **عربي RTL بالكامل** ومهيّأة للموبايل، وصفحات كورسات عامة مفهرسة لمحرّكات البحث.

## لقطات من الموقع الحقيقي

كل الصور من الموقع الشغّال، بعرض موبايل:

| | |
|---|---|
| ![الصفحة الرئيسية](screenshots/1-landing.jpg) | ![صفحة الكورس](screenshots/2-course-page.jpg) |
| الصفحة الرئيسية | صفحة الكورس العامة |
| ![حساب الطالب](screenshots/3-student-dashboard.jpg) | ![المحاضرة](screenshots/4-lecture.jpg) |
| حساب الطالب | محاضرة بفيديو |
| ![لوحة التحكم](screenshots/5-admin-panel.jpg) | |
| لوحة تحكم المدرّس | |

## عايز منصة زي دي لمدرسين أو مركز؟

في صفحة عرض مخصصة للمدرسين والمراكز التعليمية — إيه اللي بتاخده، والسعر، وإنك تجرّب منصة شغّالة قبل ما تدفع:

**https://dr-alaa-platform.pages.dev/for-teachers/**

## صفحات الكورسات

- https://dr-alaa-platform.pages.dev/courses/
- https://dr-alaa-platform.pages.dev/courses/physics-2-bac
- https://dr-alaa-platform.pages.dev/courses/physics-3-advanced
- https://dr-alaa-platform.pages.dev/courses/biology-3-bac

## إيه اللي أقدر أبنيه لك

- منصة تعليمية زي دي: كورسات، محاضرات فيديو، اشتراكات، ولوحة تحكم تديرها بنفسك.
- موقع تعريفي أو لاندنج بيدج سريعة وخفيفة.
- نظام امتحانات أونلاين بتصحيح تلقائي ودرجات.
- فيديوهات شرح عربية (مونتاج وتعليق صوتي).

## للتواصل

الإيميل: alaanour3293@gmail.com

---

## English (short)

An Arabic, right-to-left, mobile-first teaching platform for Egyptian secondary-school physics and biology, running live at **https://dr-alaa-platform.pages.dev**.

Students sign up, pick their grade and track, and see the courses they are enrolled in: chapters and video lectures. Payment is by Vodafone Cash with manual activation from the teacher's dashboard. The teacher manages courses, chapters, lectures, students and payments entirely from an admin panel, with no database work. The site is an installable PWA and sends web-push notifications when a course is activated or a new lecture is published in a student's course, filtered by the student's grade.

Built with a static front end (Cloudflare Pages), Supabase for auth and data with row-level security, and a small serverless function for push delivery.

**Available for hire:** platforms like this one, landing pages and websites, online exam systems with automatic grading, and Arabic explainer videos. Contact: alaanour3293@gmail.com

**For teachers and learning centres:** https://dr-alaa-platform.pages.dev/for-teachers/ — what you get, the starting price, and a live demo to try before paying.

## What it does not do

This is a demo with sample data. There is no database, no login and no payments; the data resets when you reload.
