GIFTGUARD Mini App — GitHub upload package

Загрузите в корень репозитория ВСЕ файлы из этого архива (не сам ZIP):
- index.html
- giftguard-brand-mark.png
- giftguard-emblem.png
- telegram-stars-3d.webp
- wrangler.jsonc

Файлы намеренно находятся в одном каталоге: создавать папку assets не нужно.
Cloudflare Workers Builds:
- Root directory: /
- Build command: оставить пустым
- Deploy command: npx wrangler deploy
Wrangler config name: giftguard-app
Assets directory: .

Не подключайте этот репозиторий к giftguard-api. Он предназначен только для существующего Worker giftguard-app.

Запуск первой сборки GIFTGUARD Mini App.
