# نشر موقع مكان للبرمجيات

موقع ثابت (HTML فقط) على **Cloudflare Pages** — مجاني.
- الحساب: `info@makanstudios.net` · المشروع: `makan-software`
- عنوان Cloudflare: https://makan-software.pages.dev
- النطاق: `soft.makanstudios.net` (سجل `CNAME` باسم `soft` في Hostinger يشير إلى `makan-software.pages.dev`)

## النشر
تلقائي: كل `git push` على `main` ينزل خلال دقيقة تقريباً.
أمر البناء: `rm -f DEPLOY.md .gitignore` · مجلد النشر: `/`

- `_headers`: مدة حفظ الصور بالمتصفح
- `404.html`: صفحة «غير موجودة»
- ملفات `google*.html`: تحقق Google Search Console، لا تُحذف

## الرجوع للسيرفر القديم
النسخة القديمة باقية على VPS مكان `76.13.144.220` (‏`/var/www/makan-software`، وتسحب من GitHub كل دقيقة).
للرجوع: احذف سجل `soft` من نوع `CNAME` في Hostinger، وأضف سجل `A` باسم `soft` وقيمة `76.13.144.220`.

## تعديل رقم الواتساب والإيميل
أعلى `<script>` في `index.html`: الثابتان `WHATSAPP` و `EMAIL`.
