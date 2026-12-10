# Säkerhet

## Rapportera ett säkerhetsproblem

Skapa **inte** ett publikt issue. Använd GitHubs privata rapportering
(*Security → Report a vulnerability* i repot) eller kontakta ägaren (GitHub `chrillegee`) direkt.
Beskriv vad, var och hur det kan återskapas. Skicka aldrig riktiga nycklar, lösenord eller persondata i rapporten.

## Grundregler

- Inga hemligheter i git: API-nycklar, tokens, lösenord, privata nycklar och `.env` hålls utanför repot
  (`.gitignore`) och sätts som secrets i Netlify/Supabase/GitHub Actions.
- I webbläsaren får bara *publika* nycklar finnas (t.ex. Supabase publishable/anon key), och bara om RLS skyddar datan.
  `service_role`/secret keys används endast på serversidan (edge functions, servrar, CI-secrets).
- Läcker en nyckel: **rotera den först**, rensa historiken sedan. En nyckel som legat i git räknas som läckt.
- Allt går via pull request med CI (lint, test, secret scanning, beroendegranskning). Ingen push direkt till `main`.

## Checklista (varje projekt, vid start och vid varje större ändring)

| # | Område | Krav |
|---|--------|------|
| 1 | Hemligheter | Inga nycklar i frontend eller git-historik. gitleaks körs i CI över hela historiken. |
| 2 | Supabase RLS | RLS på **alla** tabeller i exponerade scheman, minsta möjliga policies, `service_role` bara på serversidan. Kör Supabase *Security Advisor*. |
| 3 | Behörighet | Varje endpoint (edge/Netlify functions, RPC) kräver inloggning där det behövs och kontrollerar *vem* som får se *vad* (ingen IDOR: byte av id får aldrig ge andras data). |
| 4 | Rate limiting | Dyra eller känsliga anrop (inloggning, utskick, externa API:er) begränsas eller cachas. |
| 5 | CORS | Ingen `*` för anrop med inloggning; tillåt bara egna ursprung. |
| 6 | Indata | Validera typ/format/längd på servern. Parametriserade frågor (ingen SQL-strängbygge). Ingen `innerHTML` med osanerad data – escapa eller använd `textContent`. |
| 7 | Webhooks | Verifiera signatur (HMAC/tidsstämpel) innan något görs. |
| 8 | Filuppladdning | Begränsa typ och storlek, privata buckets med policies, aldrig körbara filer. |
| 9 | Felmeddelanden | Generiska fel till klienten (`unavailable`, `forbidden`); detaljer bara i serverloggar, utan hemligheter/persondata. |
| 10 | Headers & HTTPS | HTTPS överallt (HSTS). CSP, `frame-ancestors`/X-Frame-Options, `nosniff`, Referrer-Policy, Permissions-Policy (se `_headers`). |
| 11 | Beroenden | `npm audit` / `pip-audit` i CI, Dependabot på. Inga kända höga/kritiska i produktion. |
| 12 | Adminroutes | Inga öppna admin-/debug-/dashboard-sidor; admin kräver inloggning + rollkontroll på servern. |
| 13 | Servrar | Endast nödvändiga portar öppna; SSH (22) bara från begränsad källa, endast nyckelinloggning, ingen root-inloggning. |
| 14 | Backuper | Det finns backup (var, hur ofta) och en testad återställningsplan. |
| + | GDPR | Persondata minimeras, lagringstid bestäms, testdata är påhittad. |

## Status i detta projekt (granskning 2026-12-10)

Publik PWA på GitHub Pages ("Min Matdagbok"). Ingen backend; dagboken sparas i webbläsarens localStorage. Hämtar produktdata från Open Food Facts och Livsmedelsverket.

| # | Status | Kommentar |
|---|--------|-----------|
| 1 | OK | gitleaks över historiken: inga fynd. Inga nycklar. |
| 2–5, 7, 12, 13 | Ej aktuellt | Ingen databas, inga egna endpoints, ingen server. |
| 6 | Fixad | Produktnamn/varumärke/portion från Open Food Facts (öppet redigerbar databas), Livsmedelsverket, streckkod och felmeddelanden skrevs rått med `innerHTML` → XSS (även lagrad via localStorage). Nu `escHtml()`/`esc()`. |
| 8 | OK | Kamera används bara lokalt för streckkodsläsning. |
| 9 | OK | Inga serverfel att läcka. |
| 10 | Fixad | GitHub Pages kan inte sätta headers: CSP + Referrer-Policy som `<meta>`; SRI på ZXing från unpkg. HTTPS via GitHub Pages. X-Frame-Options/frame-ancestors går inte via meta (kräver Netlify/Cloudflare framför). |
| 11 | OK | Inga npm-beroenden; ZXing 0.20.0 fast version med SRI. |
| 14 | Notera | Data finns bara i webbläsaren på telefonen – rensas den försvinner dagboken. |

Netlify-sajterna `pointcount` och `guileless-centaur-7fe570` kör äldre, manuellt deployade versioner av samma app och har inte dessa fixar.
