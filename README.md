# نظام التصويت الإلكتروني

منصة كاملة للتصويت الإلكتروني مصممة للسياق الموريتاني، وتشمل واجهة إدارة للمراقبين وواجهة تصويت للمستخدمين وتطبيقًا للهاتف. يعتمد التحقق من هوية الناخب على رقم الهوية الوطنية (NNI)، ويستخدم Django REST Framework وJWT للمصادقة.

## المكونات

| المكون | التقنية | الموقع |
|---|---|---|
| واجهة الويب | React 19, Vite, Tailwind CSS | [`voting-system-frontend/`](voting-system-frontend/) |
| تطبيق الهاتف | React Native, Expo Router | [`voting-system-mobile/`](voting-system-mobile/) |
| واجهة البرمجة | Django 6, Django REST Framework | [`voting/voting-system/`](voting/voting-system/) |

## الميزات

- مصادقة الناخبين عبر NNI وإنشاء الحساب تلقائيًا من سجلات المواطنين.
- صلاحيات منفصلة للمسؤولين والناخبين.
- إنشاء وترشيد الانتخابات والأحزاب والمرشحين.
- تواريخ بداية ونهاية وتنقل لحالات دورة حياة الانتخابات.
- تسجيل التصويت ومنع التصويت المتكرر.
- نتائج الانتخابات وإحصاءات دورات التصويت.
- واجهات عربية وفرنسية، والعربية هي اللغة الافتراضية مع دعم اتجاه الكتابة RTL.
- واجهات مخصصة للعرض والإدارة والتصويت.

## هيكل المستودع

```text
Voting_repo/
├── voting-system-frontend/       # تطبيق الويب بـ React وVite
├── voting-system-mobile/         # تطبيق Expo/React Native
└── voting/voting-system/         # واجهة Django REST
    ├── users/                    # المصادقة وإدارة المستخدمين
    ├── citizens/                 # سجل هوية المواطنين
    ├── elections/                # الانتخابات والأحزاب والتسجيلات
    ├── candidates/               # المرشحون والصور والبيانات
    └── votes/                    # التصويت والنتائج
```

لمزيد من التفاصيل التقنية، راجع [`voting/voting-system/ARCHITECTURE.md`](voting/voting-system/ARCHITECTURE.md).

## المتطلبات

- Python 3.11 أو أحدث
- Node.js 20 أو أحدث
- npm
- Expo CLI وAndroid Studio أو محاكي iOS للتشغيل على الهاتف
- PostgreSQL اختياري للإنتاج (SQLite مستخدم افتراضيًا في التطوير)

## تشغيل واجهة Django

```bash
cd voting/voting-system
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

تكون واجهة البرمجة متاحة افتراضيًا على:

- API: <http://127.0.0.1:8000/api/>
- لوحة Django: <http://127.0.0.1:8000/admin/>

يفضل ضبط مفاتيح `SECRET_KEY` و`JWT_SIGNING_KEY` وبيانات قاعدة البيانات في ملف `.env`، ولا يُنصح بالإبقاء على القيم التطويرية في بيئة الإنتاج.

## تشغيل واجهة الويب

```bash
cd voting-system-frontend
npm install
npm run dev
```

يفترض التطبيق افتراضيًا أن واجهة Django تعمل على المنفذ `8000`. ويمكن تخصيص عنواني الواجهة والملفات عبر متغيرات بيئة Vite:

```env
VITE_API_URL=http://127.0.0.1:8000/api
VITE_MEDIA_URL=http://127.0.0.1:8000
```

ثم افتح عنوان Vite الذي يظهره الطرفية، ويُستخدم أمر البناء عبر:

```bash
npm run build
```

## تشغيل تطبيق الهاتف

```bash
cd voting-system-mobile
npm install
npm start
```

يمكن التشغيل مباشرة عبر أمر المنصة:

```bash
npm run android
npm run ios
npm run web
```

عدّل عنوان الخادم في [`voting-system-mobile/src/lib/config.js`](voting-system-mobile/src/lib/config.js) ليشير إلى عنوان جهاز التشغيل في شبكتك. على محاكي Android عادةً يكون عنوان المضيف هو `10.0.2.2`, بينما يحتاج جهاز حقيقي إلى عنوان IP المحلي للكمبيوتر، مثل `192.168.1.10`.

## الاختبارات

تشغيل اختبارات Django:

```bash
cd voting/voting-system
python manage.py test
```

تشغيل فحص الواجهة:

```bash
cd voting-system-frontend
npm run lint
npm run build
```

## الأمان والإنتاج

- لا تنشر ملف `.env` أو المفاتيح السرية.
- استخدم PostgreSQL وقيمًا قوية لـ `SECRET_KEY` و`JWT_SIGNING_KEY`.
- فعّل HTTPS وضبط `ALLOWED_HOSTS` و`CORS_ALLOWED_ORIGINS`.
- راجع صلاحيات المسؤول والناخب قبل إطلاق المنصة.
