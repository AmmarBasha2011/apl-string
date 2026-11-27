# مكتبة string للغة APL

كلمات عربية إضافية للغة APL (string).

## التثبيت

```
عمار مكتبة تحميل string
```

أو من داخل مشروعك:

```apl
استورد string
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `أحرف_كبيرة_أول_كل_كلمة` | `string.capwords` | دالة |
| `قالب_نص` | `string.Template` | دالة |
| `حروف_انجليزية` | `string.ascii_letters` | ثابت |
| `حروف_صغيرة_ثابتة` | `string.ascii_lowercase` | ثابت |
| `حروف_كبيرة_ثابتة` | `string.ascii_uppercase` | ثابت |
| `أرقام_ثابتة` | `string.digits` | ثابت |
| `رموز_خاصة` | `string.punctuation` | ثابت |
| `حروف_سداسية` | `string.hexdigits` | ثابت |
| `حروف_قابلة_للطباعة` | `string.printable` | ثابت |
| `مسافات_بيضاء` | `string.whitespace` | ثابت |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `string_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

PSF-2.0. المكتبة دي مكتوبة لـ APL، وAPL نفسها مبنية على Python ومرخّصة بنفس رخصة Python.
