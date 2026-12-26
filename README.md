# devay.se

Webbplats för [Devay AB](https://www.devay.se) — ett IT-konsultbolag i Karlskrona.

## Teknikstack

- Vanilla HTML/CSS/JS — ingen build-pipeline
- GitHub Pages (repo: `devayab/devay`) — automatisk deploy vid push till `main`
- Cloudflare — DNS (proxy avstängd)
- Domän: `devay.se` (apex) och `www.devay.se`

## Struktur

```
devay/
├── index.html              # Startsidan (hero, tjänster, om oss, case, kontakt)
├── 404.html                # Visas av GitHub Pages för adresser som inte finns
├── integritetspolicy/
│   └── index.html          # Integritetspolicy (GDPR)
├── integritetspolicy.html  # Skickar vidare till /integritetspolicy/
├── contacts/
│   └── index.html          # Skickar vidare till startsidans kontaktsektion
├── css/
│   └── style.css           # Gemensam styling (404 och policyn har även egen <style>)
├── js/
│   └── main.js             # Meny, scroll, karta efter samtycke, animationer
├── images/                 # Bilder (WebP, vissa med PNG/JPG som fallback)
├── fonts/                  # Lokalt hostade typsnitt
├── anna-backlin.vcf        # Kontaktkort som laddas ner från sidfoten
├── _config.yml             # Filer som inte ska publiceras på sajten (exclude)
├── CNAME                   # GitHub Pages custom domain → devay.se
├── robots.txt
└── sitemap.xml
```

## Kom igång

```bash
git clone https://github.com/devayab/devay.git
cd devay
python3 -m http.server 8000
# Öppna http://localhost:8000
```

## Git-flöde

- `main` är den enda branch vi arbetar med, och den ligger live på devay.se.
- `origin` är `https://github.com/devayab/devay`.
- Övriga brancher på GitHub är gamla och saknar gemensam historik med `main`.
  Merga dem inte.

## Deploy — så hamnar ändringar på devay.se

**Kort sagt: `git push origin main` ÄR deployen.** Inget behöver byggas eller
laddas upp manuellt. Testa därför lokalt innan du pushar.

### Hur det hänger ihop

```
din dator (main)  →  git push origin main
                              │
                              ▼
              GitHub: devayab/devay, branch main
                              │  GitHub Pages publicerar
                              ▼  automatiskt (ca 1–2 min)
              devay.se  (DNS via Cloudflare → GitHub Pages)
```

- GitHub Pages i repot `devayab/devay` är inställt på *Deploy from a branch*:
  `main`, rotmappen `/`. Varje push till `main` publicerar om hela sajten.
- Filer som inte ska publiceras på devay.se, till exempel den här, listas under
  `exclude` i `_config.yml`. Repot är publikt på GitHub, så de går ändå att läsa
  där. Lägg aldrig in lösenord, nycklar eller interna uppgifter.
- `CNAME`-filen talar om för GitHub Pages att sajten heter `devay.se`.
  **Ta aldrig bort den** — då kan sajten tappa sin domän.
- `www.devay.se` skickas automatiskt vidare till `devay.se`.

### Steg för steg

```bash
# 1. Hämta det senaste innan du börjar
git checkout main
git pull --ff-only origin main

# 2. Gör ändringarna
#    Ändrat css/style.css eller js/main.js? Höj versionen (se "Cache" nedan)

# 3. Testa lokalt
python3 -m http.server 8000   # öppna http://localhost:8000, klicka runt, Ctrl+C när klar

# 4. Granska och committa
git status
git diff
git add <filer>
git commit -m "fix: kort beskrivning"

# 5. Se vad som kommer gå live
git fetch origin
git log --oneline origin/main..main

# 6. Deploya
git push origin main
```

### Cache — höj versionen när CSS/JS ändras

GitHub Pages låter webbläsare cacha filer i 10 minuter. Om HTML och JS ändras
samtidigt kan en besökare få ny HTML men gammal `main.js` — då slutar saker
fungera (hänt 2026-09-26: "Visa karta"-knappen gjorde ingenting).

Därför länkas CSS och JS med ett versionsnummer:

```html
<link rel="stylesheet" href="css/style.css?v=20260926">
<script src="js/main.js?v=20260926" defer></script>
```

**Varje gång `style.css` eller `main.js` ändras:** byt `?v=` till dagens datum
(`ÅÅÅÅMMDD`) i alla HTML-filer som länkar till dem. Snabbast från repots rot:

```bash
V=$(date +%Y%m%d); sed -i '' -E "s/(style\.css|main\.js)\?v=[0-9]+/\1?v=$V/g" index.html 404.html integritetspolicy/index.html
```

### Kontrollera att det gick ut

- Vänta 1–2 minuter och ladda om devay.se med `Cmd+Shift+R` (tvingar fram ny
  hämtning i stället för webbläsarens cache).
- Status för varje publicering syns på GitHub: repot → fliken **Actions**
  (“pages build and deployment”) eller **Settings → Pages**.

### Om något gick fel — backa

```bash
git checkout main
git pull --ff-only origin main
git revert HEAD            # skapar en ny commit som tar bort den senaste ändringen
git push origin main       # publicerar den tidigare versionen igen
```

Använd `revert`, inte `reset` + `push --force` — historiken ska aldrig skrivas om på `main`.

## Kontakt

Young Fogelström, Devay AB
