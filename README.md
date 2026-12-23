# Сайт политики и поддержки

`index.html` — политика конфиденциальности, `support.html` — страница поддержки.

Порядок публикации:

1. Опубликуйте каталог на GitHub Pages по адресу
   `https://<username>.github.io/ogranka-privacy/`.
2. Проверьте, что `support.html` доступен по
   `https://<username>.github.io/ogranka-privacy/support.html`.
3. Пропишите эти адреса в `APP_PRIVACY_POLICY_URL` и `APP_SUPPORT_URL`
   в `Local.xcconfig`. Текущие значения в `Base.xcconfig` — рабочий вариант
   для аккаунта `MaxAveryanov`.
4. `app-ads.txt` положите в **корень** домена (`https://<username>.github.io/app-ads.txt`),
   а не в подпапку. Строки для файла скачайте из кабинета РСЯ и замените
   шаблон `PUBLISHER_ID`.
5. После публикации проверьте адреса через `curl -I`: должен быть HTTP 200.

Перед релизом проверьте, что политика соответствует фактическому составу SDK
(сейчас Yandex Mobile Ads, AppMetrica, KSCrash) и что уведомление РКН покрывает
новый продукт.
