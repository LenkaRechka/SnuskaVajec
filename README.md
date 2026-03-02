# 🐔 Snůška – Statistika vajec

Mobilní PWA appka na sledování denní snůšky vajec podle barev.

## Jak nahrát na GitHub Pages (zdarma)

### 1. Vytvoř si účet na GitHubu
- Jdi na [github.com](https://github.com) a zaregistruj se (je to zdarma)

### 2. Vytvoř nový repozitář
- Klikni na **"+"** vpravo nahoře → **"New repository"**
- Název: `snuska` (nebo jakýkoliv jiný)
- Zaškrtni **"Public"**
- Klikni **"Create repository"**

### 3. Nahraj soubory
- Na stránce nového repozitáře klikni **"uploading an existing file"**
- Přetáhni tam VŠECHNY soubory a složku `icons/`:
  - `index.html`
  - `manifest.json`
  - `sw.js`
  - `icons/` (celá složka se všemi PNG soubory)
- Klikni **"Commit changes"**

### 4. Zapni GitHub Pages
- Jdi do **Settings** (ozubené kolečko) → **Pages** (v levém menu)
- U "Source" vyber **"Deploy from a branch"**
- Branch: **main**, složka: **/ (root)**
- Klikni **Save**
- Za minutu bude tvoje appka dostupná na:
  `https://TVUJ-USERNAME.github.io/snuska/`

### 5. Nainstaluj na mobil
- Otevři tu URL v Chrome na mobilu
- Chrome ti automaticky nabídne **"Nainstalovat"** (zelený banner dole)
- Po instalaci máš appku s ikonou na ploše!

## Soubory
- `index.html` – hlavní aplikace
- `manifest.json` – PWA konfigurace (ikona, jméno, barvy)
- `sw.js` – Service Worker (offline podpora)
- `icons/` – ikony ve všech velikostech
