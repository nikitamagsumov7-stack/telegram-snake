# Змейка — Telegram Mini App

Это простая игра на HTML, CSS и JavaScript. Для публикации на GitHub Pages достаточно файла `index.html`.

## Публикация на GitHub Pages
1. Создайте на GitHub новый публичный репозиторий, например `telegram-snake`.
2. Загрузите в него `index.html`.
3. Откройте Settings → Pages.
4. В разделе Build and deployment выберите Deploy from a branch.
5. В Branch выберите `main`, папку `/ (root)`, затем Save.
6. Подождите публикации. Адрес будет вида `https://ВАШ-ЛОГИН.github.io/telegram-snake/`.

## Подключение к Telegram
1. Откройте Telegram и найдите официального бота `@BotFather`.
2. Отправьте `/newbot` и выполните инструкции, чтобы создать бота.
3. Отправьте `/newapp` и выберите созданного бота.
4. Укажите название и короткое описание приложения.
5. Вставьте HTTPS-адрес GitHub Pages как URL приложения.

Игра запускается и в обычном браузере. Telegram Web Apps API подключается автоматически, когда игра открыта внутри Telegram.
