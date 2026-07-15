# skrmrp3 — готовая Worker-версия

Содержимое загружается в корень GitHub-репозитория, подключённого к Cloudflare Worker `skrmrp3`.

Структура:
- `worker.js` — entry point Worker;
- `public/index.html` и `public/assets` — сайт;
- `functions` — API авторизации и общих данных;
- `schema.sql` — таблицы D1;
- `wrangler.toml` — имя Worker и D1 binding.

Cloudflare Build settings:
- Build command: пусто
- Deploy command: `npx wrangler deploy`
- Root directory: `/`

Не используйте `npx wrangler pages deploy` для этой версии.
