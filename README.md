# InvoicesMate — Website

Marketing site for **InvoicesMate**, an invoicing and financial-management app for
Australian sole traders and small businesses (invoices, quotes, expenses, GST/ABN, reports).

Live at **https://syainvoices.com** (Cloudflare, Workers Static Assets).

## Stack
Plain static HTML/CSS/JS — no build step. Brand colours and logo mirror the Flutter app
(`InvoicesMate`), Royal Sky palette (`#2563EB → #0EA5E9`).

## Structure
- `index.html` — landing page
- `privacy.html`, `terms.html`, `support.html` — legal & support
- `i/index.html` — live invoice/quote page. The app shares `https://syainvoices.com/i/#<token>`
  with clients: **do not move or rename it**.
- `css/style.css` — styles
- `js/main.js` — nav behaviour
- `images/`, `screens/` — logo and screenshots
- `wrangler.jsonc`, `.assetsignore`, `_headers` — Cloudflare config (see below)

## Local preview
```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Publicar (Cloudflare)

Desde el 8-dic-2026 el sitio vive en Cloudflare, con la misma receta que
syatortillerias.com.mx (`SYA-PaginaWeb/cloudflare-sitio/README.md`). Antes estaba en
GitHub Pages.

**Un push a `main` NO publica.** Para publicar, desde la raíz del repo:

```bash
npx wrangler deploy
```

Sube la raíz del repo menos lo que lista `.assetsignore` (`.git`, este README,
`wrangler.jsonc`…). No hay build. Después, comprobar:

```bash
curl -sI https://syainvoices.com/ | head -1          # 200
curl -sI https://syainvoices.com/i/ | head -1        # 200
curl -sI https://www.syainvoices.com/x | grep -i location   # 301 a https://syainvoices.com/x
```

| Pieza | Dónde |
|---|---|
| Worker `invoicesmate-web` (archivos estáticos) | `wrangler.jsonc`; copia de prueba con `noindex` en https://invoicesmate-web.saul-hussep.workers.dev |
| Dominio `syainvoices.com` | Custom Domain del Worker (`routes` en `wrangler.jsonc`); Cloudflare pone DNS y certificado |
| `www` | CNAME con proxy + Redirect Rule `www a dominio principal (301)`: `(http.host eq "www.syainvoices.com")` → `concat("https://syainvoices.com", http.request.uri.path)`, conserva query string |
| Correo | Email Routing: `support@`, `privacy@` y catch-all reenvían al Gmail del dueño. Solo recibe; no hay SMTP para enviar desde el dominio |
| URLs | `/privacy.html` redirige a `/privacy` (y así las demás); `/i` a `/i/`. Lo que no existe da 404 |

## Dominio y DNS

- Registrador: **Hostinger** (vence 2027-01-04). Nameservers: `jay.ns.cloudflare.com`,
  `sneh.ns.cloudflare.com`. Hostinger ya no hace DNS ni hosting para este dominio.
- DNS en Hostinger antes de migrar (respaldo, 8-dic-2026):

  | Tipo | Nombre | Valor | TTL |
  |---|---|---|---|
  | CNAME | www | syainvoices.com | 300 |
  | ALIAS | @ | shussep.github.io | 300 |
  | A | @ | 2.57.91.91 (página de "dominio estacionado" de Hostinger) | 50 |

  Ese A de estacionamiento mandaba a casi todos los visitantes a Hostinger, y por eso
  GitHub Pages no pudo renovar su certificado (venció 2026-11-23): el sitio y los
  links `/i/#…` estaban caídos antes de la migración.
