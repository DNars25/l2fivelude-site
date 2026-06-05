# L2Fivelude — Site

Site estático oficial do servidor **L2Fivelude** (Lineage 2 Classic Saviors).

- **Frontend:** HTML estático hospedado na Vercel
- **Assets pesados:** Cloudflare R2 via `assets.l2fivelude.com`
- **Painel admin:** `painel.l2fivelude.com` (VM separada)
- **Gameserver:** ports 2106/7777 (VM separada)

## Deploy

Auto-deploy via push em `main`. Configuração em `vercel.json`.

## Estrutura

- `index.html` — landing principal
- `404.html` — not found page
- `vercel.json` — security headers

Mantido por [@DNars25](https://github.com/DNars25).
