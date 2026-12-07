# AUTO PŘEHLED – návod

**Adresa aplikace:** https://n3ptunone.github.io/auto-prehled/

## Instalace do Androidu
1. Otevři adresu v **Chromu**.
2. Klepni na **⋮ → Přidat na plochu → Instalovat**.
3. Na ploše se objeví ikona s budíkem. Aplikace běží přes celou obrazovku a funguje i **bez signálu**
   (internet potřebuje jen AI).

Při prvním spuštění vyplníš údaje o autě. Odkaz můžeš poslat komukoliv, každý má svoje vlastní data.

## Zálohy (Více → Záloha a data)
- **⬇ Uložit zálohu do telefonu** – soubor `auto-prehled-zaloha-DATUM.json` se uloží do složky *Stažené*.
- **☁ Uložit na Google Disk** – otevře sdílení, v něm vyber **Disk**.
- **📂 Vybrat soubor zálohy** – obnovení ze Stažených nebo z Google Disku.
- Když přes 30 dní nebude záloha, aplikace ti to připomene na hlavní obrazovce.
- Data jsou jen v telefonu. Když aplikaci odinstaluješ nebo vymažeš data Chromu, záznamy zmizí – proto zálohuj.

## AI pomocník zdarma (Více → AI asistent)
- **Gemini**: bezplatný klíč z https://aistudio.google.com/apikey (Google účet, bez platební karty).
  Umí odpovídat na otázky k autu a **číst účtenky z fotky**. Klíč zůstává jen v telefonu, do záloh se neukládá.
  Rozmazanou fotku aplikace odmítne.
- **Zkopírovat dotaz**: dotaz vložíš do libovolné AI a odpověď vložíš zpět.

## Aktualizace aplikace
1. Na https://github.com/N3PTUNONE/auto-prehled klikni na **Add file → Upload files**
   a přetáhni upravené soubory (hlavně `index.html` a `sw.js`). Potvrď **Commit changes**.
2. Při každé změně zvyš v `sw.js` číslo verze (`auto-prehled-v3` → `auto-prehled-v4`).
3. Telefon si novou verzi stáhne při dalším spuštění s internetem, data zůstanou.

## Vyzkoušení na počítači
```
py -m http.server 8000 --directory "E:\AI model\AutoPrehled"
```
a otevři http://localhost:8000
