# eyes_qr

Страница контактов магазинов EYES в Баку. [Открыть страницу EYES](https://eyes-contacts.pages.dev/)

- `site/index.html` содержит страницу с контактами Abşeron, 28 May и İnqilab.
- `qr/EYES-QR.svg` подходит для печати. `qr/EYES-QR.png` подходит для отправки как изображение.

## Обновление страницы

После изменения `site/index.html` опубликуйте папку `site` в существующий проект Cloudflare Pages `eyes-contacts`.

```sh
npx wrangler pages deploy ./site --project-name eyes-contacts --branch main
```

Постоянный адрес проекта используется в обоих файлах QR-кода.
