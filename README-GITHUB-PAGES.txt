# INSTROY — сайт для GitHub Pages

Загрузите ВСЁ содержимое этой папки в ветку `main` (или `gh-pages`) репозитория
на GitHub: index.html, 404.html, .nojekyll, privacy/, cookies/, _next/, photo/,
fonts/, images/, favicon.*, manifest.webmanifest, robots.txt, sitemap.xml.

ВАЖНО для Windows: включите отображение скрытых файлов и убедитесь, что .nojekyll
попал в репозиторий (он отключает обработку Jekyll и сохраняет папку _next/).

В репозитории: Settings → Pages → Build and deployment → Source: Deploy from a branch,
Branch: main / (root), Save. Через 1–3 минуты сайт будет по адресу
https://<логин>.github.io/<репозиторий>/

ВАЖНО: не открывайте index.html двойным кликом с диска (file:///...).
Браузер не запускает часть скриптов Next.js с диска — используйте GitHub Pages
(после загрузки) или локальный HTTP-сервер (в папке сайта: python -m http.server 8000,
затем http://localhost:8000).

Способы загрузки:
- просто перетащить файлы/папку в GitHub (Add file → Upload files) — до 100 файлов за раз;
- git: скопировать содержимое в корень репозитория, git add ., git commit, git push.

Свой домен:
1. Settings → Pages → Custom domain → вписать домен (например, instroy.ru), Save.
2. В папке DNS вашего домена создать запись CNAME/ALIAS на <логин>.github.io (или A-записи GitHub Pages).
3. Включить Enforce HTTPS. Файл CNAME можно добавить в корень папки с содержимым домена; 
   он же появится автоматически после Save.

Подпапка репозитория: ресурсы в этом архиве уже относительные (./ на главной, ../ на
внутренних страницах), поэтому сайт работает и по адресу
https://<логин>.github.io/<репозиторий>/, и на своём домене, и в корне <логин>.github.io.
На странице 404 ссылки на «Политику»/«Cookies» могут не сработать на чужом вложенном адресе
(ссылка «На главную» работает) — это ограничение относительных путей GitHub Pages.
Если вы публикуете сайт в корне пользователя (репозиторий <логин>.github.io) — тоже работает.

ЧТО НЕ РАБОТАЕТ В СТАТИКЕ:
- форма заявок (отправка шла на серверный /api/leads), кнопки открывают форму, но отправка не проходит;
- /admin (загрузка фото в базу);
- адреса сайта в canonical/OpenGraph/sitemap.xml сейчас указывают https://instroy.ru
  — для домена username.github.io/<repo> их нужно пересобрать с этим адресом:
  NEXT_PUBLIC_SITE_URL=https://username.github.io/repo node scripts/export-static.mjs
  затем повторить export-github-pages.mjs (он в архиве рядом как export-static.mjs).
- robots.txt/sitemap.xml — статические файлы; ссылки на них не мешают работе сайта.

Готовый серверный вариант (форма + админка) — только на Node-хостинге, не на GitHub Pages.
