## التكامل المستمر والنشر التلقائي باستخدام GitHub Actions

تم إعداد ملف `jekyll-docker.yml` لتشغيل Jekyll باستخدام Docker تلقائيًا عند كل عملية دفع (Push) على الفرع الرئيسي.

### طريقة العمل:

1. يتأكد GitHub Actions من تثبيت Docker في بيئة التشغيل.
2. يقوم بتشغيل Jekyll داخل حاوية Docker.
3. يتم توليد الموقع في مجلد `_site`.
4. يمكن دمجه لاحقًا مع GitHub Pages للنشر التلقائي.

### ملف Workflow:
```yaml
# jekyll-docker.yml
name: Build Jekyll site with Docker

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Build site with Docker
        run: |
          docker run --rm \
          -v ${{ github.workspace }}:/srv/jekyll \
          jekyll/jekyll:latest \
          jekyll build