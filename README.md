# eyes_qr

Страница контактов магазинов EYES в Баку. [Открыть страницу EYES](https://eyes-contacts.pages.dev/)

- `site/index.html` содержит страницу с контактами Abşeron, 28 May и İnqilab.
- `qr/EYES-QR.svg` подходит для печати. `qr/EYES-QR.png` подходит для отправки как изображение.

## Обновление страницы

После пуша в `main` GitHub Actions публикует папку `site` в существующий проект Cloudflare Pages `eyes-contacts`. Результат виден в разделе [Actions](https://github.com/Rzaev125/eyes_qr/actions).

Для публикации workflow использует переменную `CLOUDFLARE_ACCOUNT_ID` и секрет `CLOUDFLARE_API_TOKEN` с разрешением `Cloudflare Pages: Edit` на аккаунт проекта.

Постоянный адрес проекта используется в обоих файлах QR-кода.
