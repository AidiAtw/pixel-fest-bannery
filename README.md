# Reklamní bannery – Pixel Fest 2027

Dvě reklamy jedné kampaně a ukázkový web, na kterém jsou vložené.
Stačí otevřít `index.html` v prohlížeči.

## Kampaň

**Pixel Fest 2027** je vymyšlený školní LAN turnaj (20. 3. 2027, školní tělocvična,
vstup zdarma, ceny za 10 000 Kč).

**Cílová skupina:** studenti středních škol (15–19 let), kteří hrají počítačové hry
a čtou školní web nebo zpravodaj.

Obě reklamy mají stejné barvy (tmavě fialová, žlutá, růžová, tyrkysová), stejná
písma (pixelové Press Start 2P pro logo a tlačítko, Rubik pro text) a stejnou
pixelovou grafiku ovladače. Každý banner má vlastní kompozici: široký je
v jednom řádku, čtvercový má prvky pod sebou.

## Soubory

- `index.html`, `style.css` – ukázkový web „Školní zpravodaj“ s oběma reklamami
- `landing.html`, `landing.css` – cílová stránka, kam vedou obě reklamy
- `bannery/staticky/banner_728x90.png` – varianta A, statický banner
- `bannery/html5/` – varianta B, animovaný HTML5 banner (index.html, style.css, fonts/)
- `fonts/` – písma pro cílovou stránku

| Varianta | Rozměr | Technologie | Velikost |
|---|---|---|---|
| A – statický | 728 × 90 px | PNG | 16,6 kB (16 629 B) |
| B – animovaný | 300 × 250 px | HTML + CSS | 93,8 kB (93 842 B) – součet všech souborů ve složce `bannery/html5` |

Většinu velikosti HTML5 banneru tvoří písma (82 kB). Samotné HTML a CSS mají asi 12 kB.

## Vložení do webu

- **Statický banner:** `img` obalený odkazem `a`.
- **HTML5 banner:** `iframe` se šířkou 300 a výškou 250. Odkaz uvnitř banneru má
  `target="_blank"` a `rel="noopener noreferrer"`, takže se cílová stránka otevře
  v nové záložce, ne uvnitř iframu.

Obě reklamy mají na stránce vlastní místo s popiskem „Reklama“ a nic nepřekrývají.
Na mobilu se statický banner zmenší na šířku obrazovky.

## Odkazy a UTM

Obě reklamy vedou na `landing.html` se stejnými UTM parametry, liší se jen `utm_content`:

```
landing.html?utm_source=skolni_zpravodaj&utm_medium=display&utm_campaign=pixel_fest_2027&utm_content=static_728x90
landing.html?utm_source=skolni_zpravodaj&utm_medium=display&utm_campaign=pixel_fest_2027&utm_content=html5_300x250
```

Cílová stránka pro kontrolu vypíše, ze kterého banneru návštěvník přišel.

## Animace HTML5 banneru

Celá animace je v CSS (`@keyframes`), trvá 8 sekund a opakuje se:

1. ovladač přijede zleva a poskočí
2. logo „blikne“ jako při zapínání staré hry
3. nadpis přijede ze stran, částka se zvětší
4. objeví se datum
5. vyjede tlačítko a dvakrát pulzne
6. na konci vše zmizí a začne se znovu

Kdo má v systému vypnuté animace (`prefers-reduced-motion`), uvidí rovnou hotový banner.

## Kdy statický a kdy animovaný banner

**Statický** bych zvolil, když chci jednoduchou a levnou reklamu, která se rychle
načte a funguje všude, třeba jako široký pruh nad článkem. Je vhodný i tam, kde by
animace čtenáře rušila, nebo když reklamní systém animace nepovoluje.

**Animovaný** bych zvolil, když potřebuju upoutat pozornost a sdělení je delší,
takže ho můžu ukázat postupně (logo, nabídka, datum, tlačítko). Za to je potřeba
víc práce, soubory jsou větší a animace nesmí být tak rušivá, aby obtěžovala.

## Jak byl statický banner vytvořen

Návrh jsem udělal v HTML a CSS a uložil jako obrázek PNG v přesném rozměru
728 × 90 px (screenshot v prohlížeči). Díky tomu má stejné barvy a písma jako
HTML5 banner. Při tvorbě jsem používal AI.
