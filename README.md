# Web – Mgr. Martina Boráková (psycholog)

Jednoduchý statický web pro psychologickou praxi **Mgr. Martiny Borákové**.  
Web slouží k základní prezentaci, informacím o službách a k objednání klientů.

---

## 📁 Struktura projektu

/
├─ index.html # hlavní stránka webu
├─ martina.jpg # profilová fotografie
└─ README.md

yaml
Zkopírovat kód

---

## 🚀 Nasazení (Netlify)

Web je nasazen pomocí **Netlify** a propojen s **GitHub** repozitářem.

### Postup nasazení:
1. Netlify → **New site from Git**
2. Vybrat **GitHub** a tento repozitář
3. Build command: _(prázdné)_
4. Publish directory: `/`
5. Deploy

Každý `push` do GitHubu automaticky spustí nový deploy.

---

## 🛠 Úpravy obsahu

Veškerý obsah webu je v souboru `index.html`.

Typické úpravy:
- texty: přímo v HTML
- fotografie: nahradit soubor `martina.jpg`
- ceny / služby: sekce **Služby & ceny**
- kontaktní údaje: sekce **Kontakt**

---

## 🔒 Soukromí a cookies

- Web nepoužívá cookies
- Reklamní odkazy používají ?v=a pro Prahu a ?v=b pro online. Pouze po dobrovolném zaškrtnutí se při prvním kliknutí na SMS, e-mail či telefon odešle na stejný web požadavek HEAD bez těla, cookies, parametrů a referreru. Žádné identifikátory návštěvníků se nevytvářejí. Hosting standardně zpracovává technické údaje požadavku včetně IP adresy.
- V Netlify Observability vyberte produkční doménu, metodu HEAD a cestu /count/a.txt nebo /count/b.txt. Počty zahrnují jen část kliknutí. Znovunačtení stránky umožní další započítání. Z údajů nelze vyčíst odeslání zprávy ani rezervaci.
- Na náhledu lze zkontrolovat obě mobilní varianty na /tests/mobile.html.
- Neobsahuje kontaktní formulář (zatím)

---

## Aktualizace ochrany webu

Netlify načítá pravidla CSP ze souboru `_headers`. Když upravíte vložený JavaScript nebo CSS, přepočítejte otisky z kořene repozitáře a upravte příslušné hodnoty `script-src` nebo `style-src` ve stejném PR. Stačí vestavěné moduly Node.js.

```sh
node -e "for(const file of ['index.html','tests/mobile.html']) for(const [,tag,body] of require('node:fs').readFileSync(file,'utf8').replace(/\\r\\n?/g,'\\n').matchAll(/<(script|style)>([\\s\\S]*?)<\\/\\1>/g)) console.log(file,tag,'sha256-'+require('node:crypto').createHash('sha256').update(body).digest('base64'))"
```

V náhledu ověřte hlavní stránku, `/?v=a`, `/?v=b` a `/tests/mobile.html`. Zkontrolujte fotografii, oba nadpisy a odkazy SMS a e-mail. Před sloučením zkontrolujte i případné změny pravidel a oprávnění v souborech `_headers` a `.github/CODEOWNERS`.

---

## ⚠️ Upozornění

Web neslouží k poskytování krizové intervence.  
V akutních krizových stavech je nutné kontaktovat:
- **112** – záchranná služba  
- **116 123** – Linka první psychické pomoci

---

## ✏️ Poznámky k rozšíření (do budoucna)

Možná budoucí vylepšení:
- samostatná stránka „Ochrana osobních údajů“
- kontaktní formulář (Netlify Forms)
- online objednávání
- druhý jazyk (EN)

---

© Mgr. Martina Boráková