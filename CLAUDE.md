# APG Garage — memorie proiect (brain)

Aplicație web pentru service auto „APG Garage", pe Cloudflare Workers + D1 + Hono
(TypeScript, HTML server-rendered cu template literals). Producție: https://apg-garage.ro

## Flux de lucru / deploy
- Branch de dezvoltare: `claude/stoic-bell-sCWVg`.
- Edit → typecheck (`./node_modules/.bin/tsc --noEmit`) → build check
  (`./node_modules/.bin/wrangler deploy --dry-run`) → commit → push → PR → squash-merge în `main`.
- Cloudflare Workers Builds redeployează automat din `main` (~1–2 min).
- După merge, resetez branch-ul local la `origin/main` și force-push pe branch.
- Mediul: cwd revine la /home/user; `node_modules` se șterge des → `npm install` + `cd /home/user/apg`.
- Fără acces direct la DB producție. Pattern: `CREATE TABLE IF NOT EXISTS` / `ALTER TABLE ADD COLUMN`
  (try/catch) + seed-if-empty / `ON CONFLICT DO NOTHING` ca să populez producția fără migrări.
- D1: baza `apg-garage`, id `8fbb0133-344c-4a95-b11c-553a3cc94bd0`.

---

## APLICAȚIA DE TELEFON (APK admin) — detalii importante

Aplicație **Android** pentru administrarea service-ului (programări, mesaje, devize, clienți etc.).
Este un **TWA** (Trusted Web Activity) — un „înveliș" subțire peste site-ul admin, deci se
**actualizează singur** când modificăm site-ul; NU trebuie reinstalat APK-ul la fiecare schimbare.

### Identitate app
- Package / applicationId: **`ro.apggarage.admin`**
- Nume: „APG Garage Admin" / launcher „APG Admin"
- Host: `apg-garage.ro`, startUrl `/admin` (se deschide direct în admin, fullscreen)
- Web manifest: `https://apg-garage.ro/manifest-admin.json`
- `minSdkVersion: 24` (cerut de androidbrowserhelper 2.7.4)
- Versiune curentă: appVersionName `1.0.0`, appVersionCode `1`
  (la rebuild, incrementează `appVersionCode` în `twa/twa-manifest.json`)

### Semnare (keystore) — A SE PĂSTRA, necesar pentru update-uri viitoare
- Keystore commit în repo: `twa/android.keystore`
- Alias cheie: **`apg`**
- Parolă store + parolă cheie: **`ApgGarage2026`**
- Copie trimisă userului ca `apg-admin.keystore` (să o păstreze offline).
- Digital Asset Links SHA-256 fingerprint:
  `36:0E:A8:54:9F:96:26:EA:64:28:2F:6E:43:BC:89:DD:C1:3F:B7:5E:76:12:0F:A0:14:D6:23:EC:39:AF:50:35`

### Cum se construiește APK-ul (build-ul local e blocat de proxy → se face în CI)
- Mediul de aici NU poate compila APK: Android SDK (`dl.google.com`) și PWABuilder/azurewebsites.net
  sunt blocate de proxy (403). De aceea build-ul rulează pe **GitHub Actions**.
- Workflow: `.github/workflows/build-apk.yml` (Bubblewrap pe ubuntu-latest).
  - Trigger: `workflow_dispatch` + `push` pe `main` cu modificări în `twa/**` sau workflow.
  - Simlink `$ANDROID_SDK_ROOT/cmdline-tools/latest → $ANDROID_SDK_ROOT/tools` (fix path Bubblewrap).
  - `bubblewrap update` apoi `bubblewrap build --skipPwaValidation`, parole prin env
    `BUBBLEWRAP_KEYSTORE_PASSWORD` / `BUBBLEWRAP_KEY_PASSWORD=ApgGarage2026`.
  - Copiază `twa/app-release-signed.apk` → `public/download/apg-admin.apk` și commit cu `[skip ci]`.
- Config Bubblewrap: `twa/twa-manifest.json`.
- NU se poate declanșa `workflow_dispatch` via MCP (403) → se declanșează prin push pe `twa/**`.

### Unde trăiește APK-ul și descărcarea
- APK servit ca asset: `public/download/apg-admin.apk` (~1.2 MB). Servit de Workers Assets.
- Pagina de descărcare din admin: **`/admin/aplicatie`** (link „App" în nav; buton descărcare + cod QR
  via cdnjs qrcodejs + instrucțiuni instalare). Cod: `src/routes/admin/aplicatie.ts`.
- Digital Asset Links publicat la `/.well-known/assetlinks.json`
  (`public/.well-known/assetlinks.json` + rută în `src/index.ts`).
- Manifest admin separat: `public/manifest-admin.json`
  (`{"id":"/admin","start_url":"/admin","scope":"/",...}`); `layout.ts` alege
  `manifestHref = nav==='admin' ? '/manifest-admin.json' : '/manifest.json'`.

### iPhone
APK-ul e doar Android. Pe iPhone se folosește „Instalează aplicația" (PWA):
Safari → Partajează → Adaugă pe ecranul principal.

---

## Alte sisteme cheie (pe scurt)
- **PWA**: `public/manifest.json` (+ `manifest-admin.json`), service worker `public/sw.js`
  (versionare cache); buton install + `beforeinstallprompt` în `layout.ts`.
- **Notificări**: dispatcher central `src/lib/notificari.ts` (`notifica()`); panou admin + jurnal +
  mai mulți destinatari + buton test. Programare nouă → toți userii de tip angajat
  (`getAngajatiEmails`) + admini. Mesaj contact → alertă admin + confirmare client.
- **Email**: Gmail API (OAuth2 refresh token) ca sender principal; Resend fallback
  (Resend trimite doar de pe domeniu verificat, nu de pe Gmail → Reply-To pe Gmail).
  Web Push cu VAPID (ES256 JWT, payload-less).
- **Invitații angajați**: `src/lib/invite.ts` — token HMAC (include hash-ul parolei = one-time),
  `ensureContActivat` (coloană `cont_activat`); în admin se vede cine și-a setat parola.
- **Pagini servicii editabile din admin**: `src/lib/serviciiSeo.ts` (tabel `servicii_seo`,
  defaults cu `ON CONFLICT(slug) DO NOTHING`) + editor `src/routes/admin/servicii-seo.ts`
  la `/pagini-servicii`. Public: `/servicii` și `/servicii/:slug` citesc din DB.
  Pagini adăugate recent: `sistem-racire`, `asistenta-circuit`.
- **Prețuri**: `src/lib/preturiSeed.ts` (`ensurePretRacire`).
- **Tutorial admin**: `src/routes/admin/ghid.ts` la `/ghid`.
- **Anti-spam contact**: honeypot (`website`) + checkbox `confirm_uman` în `src/routes/public.ts`.
- **Recenzii**: afișate cu prenume + inițiala numelui (`numeScurt`).
- **Link-uri**: CSS doar `a { color: inherit; }` (NU `:link/:visited`, altfel suprascrie `.btn-*`).
- **Cache**: HTML public cu `Cache-Control: private, no-cache` (middleware în `src/index.ts`).
