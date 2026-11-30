# Odpočet premiéry filmu JULISKA

Malý statický odpočet do článku [Cihla & architektura: JULISKA film](https://www.klinkercentrum.cz/novinka-film-juliska-bod-architekti) na webu Klinker Centrum.

Odpočet končí **ve čtvrtek 3. prosince 2026 v 7:30**, čas **Europe/Prague**. To je okamžik `2026-12-03T07:30:00+01:00` (prosinec je středoevropský čas, UTC+1, ne letní čas). Hodinu lze změnit na jednom místě.

Redakční systém článku typicky smaže značku `script`. Nejspolehlivější vložení je proto **iframe** na veřejnou adresu souboru `embed/index.html`. Ten soubor je zároveň celý odpočet v jednom HTML (CSS i JavaScript uvnitř), bez buildu a bez knihoven.

## Místní náhled

Ve složce projektu:

```bash
python3 -m http.server 4178 --bind 127.0.0.1
```

Otevřete [http://127.0.0.1:4178/](http://127.0.0.1:4178/). Náhled článku je na úvodní stránce, samotný odpočet na [http://127.0.0.1:4178/embed/](http://127.0.0.1:4178/embed/). Soubor neotevírejte přímo z disku (`file://`), iframe by se choval jinak.

## Zveřejnění na GitHub Pages

1. Na GitHubu vytvořte veřejný repozitář, například `juliska-odpocet`.
2. Nahrajte do něj `index.html`, `README.md`, složku `embed` a soubor `.nojekyll`. Soubor `.nojekyll` říká GitHub Pages, ať stránku nespouští přes Jekyll.
3. V repozitáři otevřete **Settings → Pages**. Jako zdroj zvolte větev `main` a složku `/` (root).
4. Po chvíli bude náhled na `https://VAS-UCET.github.io/juliska-odpocet/` a odpočet na `https://VAS-UCET.github.io/juliska-odpocet/embed/`.
5. `VAS-UCET` nahraďte názvem svého účtu. Když repozitář pojmenujete jinak, změní se i prostřední část adresy.

Stejné soubory lze vystavit na jakémkoli statickém hostingu. Do článku patří veřejná adresa souboru `embed/index.html`.

## Kód do článku

```html
<iframe
  src="https://VAS-UCET.github.io/juliska-odpocet/embed/"
  title="Odpočet do premiéry filmu JULISKA"
  width="100%"
  height="130"
  frameborder="0"
  loading="lazy"
  style="border:0;width:100%;max-width:100%;"
></iframe>
```

`VAS-UCET` je zástupný účet. Než je stránka veřejná, iframe na tuto adresu nic neukáže.

## Změna data a času

V `embed/index.html` je na začátku skriptu objekt `PREMIERE`:

```javascript
const PREMIERE = {
  date: "2026-12-03",
  time: "07:30",
  title: "JULISKA",
  timeZone: "Europe/Prague",
};
```

Upravte `date` (`RRRR-MM-DD`), `time` (`HH:MM`) a případně `title`. Pásmo neměňte, ať premiéra nastane pro všechny ve stejný okamžik. Prohlížeč diváka se nepoužívá.

Bez úpravy souboru lze termín přepsat v adrese iframe:

```text
https://VAS-UCET.github.io/juliska-odpocet/embed/?date=2026-12-03&time=18:30&title=JULISKA
```

Parametry `date`, `time` a `title` mají přednost před objektem. Neplatné hodnoty se ignorují a zůstane termín ze souboru. `time` je vždy čas v Praze.

## Po premiéře

Jakmile okamžik nastane, čísla zmizí. Místo nich se zobrazí věta, že film je ke zhlédnutí na webu Klinker Centrum a na earch.cz. Odkaz Klinker Centrum vede na článek, odkaz earch.cz na [https://www.earch.cz/](https://www.earch.cz/). Odpočet neobsahuje vymyšlenou adresu filmu a neukáže záporná čísla.

## Když redakce iframe nepustí

Editor článku musí iframe povolit. Když vizuální editor smaže i iframe, kód vloží ten, kdo spravuje šablonu webu, ne redaktor v editoru.

Soubor `embed/index.html` lze vložit přímo jen tam, kde redakce nechá projít surové HTML včetně značky `script`. U článku na klinkercentrum.cz s tím nepočítejte.

## Co je na stránce odpočtu

- Nad pruhem je věta „Do premiéry filmu Rezidence Juliska zbývá:“, Poppins tučně, 12 px.
- Pruh má barvu `#1D1E19` a rozměr asi 400×80 px. Bílá čísla, pod nimi Poppins verzálkami: DNÍ, HODIN, MINUT, VTEŘIN.
- Čísla mají pevnou šířku, aby se layout při změně sekundy neposouval.
- Skrytý text pro čtečku oznamuje zbývající čas jednou za minutu, ne každou sekundu. Po premiéře oznámí hotový stav.
