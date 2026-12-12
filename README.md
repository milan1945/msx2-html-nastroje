[readme.md](https://github.com/user-attachments/files/36264780/readme.md)
# msx2-html-nastroje
vlastni html nastroje pouzivane a vytvorene pri tvorbe hry v MSXGL 1.5.0  
# 🎮 MSX2 Vývojářské Nástroje (MSX2 Developer Suite)

Sada bezplatných webových nástrojů pro všechny nadšence a vývojáře, kteří tvoří hry nebo programy pro retro počítače standardu **MSX / MSX2**. 

Všechny aplikace jsou napsané v čistém HTML a JavaScriptu. Fungují **zcela offline** (přímo ve vašem webovém prohlížeči bez nutnosti připojení k internetu) a generují hotový **C kód** připravený pro integraci v moderních vývojových prostředích (např. **MSXgl**).

---

## 📦 Obsah balíčku nástrojů

### 1. 🧱 MSX2 Tile Editor & Stylizer (`msx2_tile_editor.html`)
*   **Popis:** Pokročilý editor dlaždic (tiles) a herních map pro grafické režimy MSX2.
*   **Funkce:** Automatické zmenšení jakéhokoli obrázku (PNG/JPG) do MSX2 rozlišení (256×212). Obsahuje integrovaný filtr pro vyhlazování detailů a kvantizaci barev. Možnost kreslení, vyplňování, klonování a razítkování dlaždic po mapě.
*   **Export:** Generuje kompletní `.h` soubory obsahující MSX2 paletu v 12-bitovém formátu (0xGRB), packed 4bpp data jednotlivých jedinečných dlaždic a výsledné pole mapy. Automaticky čistí nepoužívané dlaždice a slučuje duplicity.

### 2. 👾 MSX2 Screen 5 Studio (`msx2_screen5_studio.html`)
*   **Popis:** Komplexní grafické studio specializované na **SCREEN 5**.
*   **Funkce:** Rozdělené pracovní prostředí pro tvorbu herního světa (map) a animovaných spritů (postaviček). Podporuje správu až 16 animačních snímků, funkci *Onion skin* (stínové zobrazení předchozího snímku) a možnost psaní textů na mapu pomocí integrovaného generátoru fontů. Obsahuje pokročilý editor kolizních masek (10 typů kolizí).
*   **Export:** C kód mapy a kompletní struktura spritů rozřezaná na kompatibilní bloky 16x16 pro MSXgl.

### 3. 🎵 Skladatel - PSG Studio (`psg_studio_composer.html`)
*   **Popis:** Hudební tracker a editor zvukových efektů pro zvukový čip PSG (AY-3-8910).
*   **Funkce:** Tříkanálový sekvenční editor (Kanál A/B pro tóny, Kanál C pro tóny nebo obálky/presety + dedikovaná noise/šumová stopa). Nabízí interaktivní pianko, ovládání BPM, nastavení hlasitosti pro každou buňku, jemné ladění pitch (kolečkem myši) a detailní editor obálek (Envelopes) se 100 pozicemi pro presety. Obsahuje simulaci zvuku čipu přímo v prohlížeči pomocí Web Audio API.
*   **Export:** Vyexportuje JSON projektu pro možnost pokračování v práci, hudební data jako `.h` soubor, a také hotový zdrojový kód přehrávače (`player.h` a `main.c`) pro okamžité spuštění na MSX.

---

## 🚀 Jak nástroje spustit?

1. Stáhněte si tento repozitář jako **ZIP archív** (tlačítko `Code` -> `Download ZIP`) a rozbalte ho v počítači.
2. Dvakrát klikněte na kteroukoli z HTML aplikací.
3. Aplikace se okamžitě otevře ve vašem webovém prohlížeči. **Internet není potřeba.**

---

## 💬 Poděkování, testování a opravy

Budu nesmírně rád za jakékoli **testování, zpětnou vazbu nebo případné opravy kódu**! Pokud narazíte na chybu nebo máte nápad na vylepšení, neváhejte založit *Issue* nebo poslat *Pull Request* přímo zde na GitHubu.

---

## 📜 Licenční podmínky (ZDARMA PRO VŠECHNY)

Tyto nástroje dávám k **plnému a svobodnému použití pro všechny lidičky**, které baví tvorba a vývoj v kouzelném prostředí MSX!

**⚠️ Důležité pravidlo:**
Tyto nástroje jsou šířeny pod licencí **Freeware / Open Source**. Musí být distribuovány **POUZE ZDARMA**. Nikdo nemá právo tyto aplikace ani jejich upravené verze prodávat, zpoplatňovat nebo jakkoli komerčně zneužívat. 

Tvořte, hrajte si a ať vám nástroje dobře slouží při oživování MSX scény! 🎮🕹️
