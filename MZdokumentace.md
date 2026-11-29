# Technická dokumentace projektu C# – studijní kniha

## 1. Přehled

Projekt je statická webová studijní kniha pro výuku C#. Nejde o aplikaci postavenou na Reactu ani o serverový projekt: uživatelské rozhraní, styly a aplikační logika jsou v `index.html`, zatímco obsah kapitol je v samostatném souboru `mistrove zapisy.md`.

Při běžném provozu se data neposílají na backend. Prohlížeč načte Markdown, převede ho na interní seznam kapitol a jednotlivé části vykresluje do stránky. Stav dokončených témat a několik nastavení se ukládají do `localStorage` prohlížeče.

## 2. Soubory projektu

| Soubor | Účel |
|---|---|
| `index.html` | HTML struktura aplikace, veškeré CSS a JavaScript: načtení obsahu, parsování Markdownu, vykreslení knihy, navigace, vzhledy a ukládání postupu. |
| `mistrove zapisy.md` | Primární zdroj výukových textů. Obsahuje úvodní kapitolu 00 a témata 01–37. |
| `logo red.png` | Obrázek loga použitý v záhlaví postranní navigace. |
| `kralik.gif` | Animovaný obrázek králíka v dolní části rozhraní. Jeho pohyb řídí JavaScript v `index.html`. |
| `MZdokumentace.md` | Tato technická dokumentace; aplikace ji při běhu nenačítá. |

Projekt neobsahuje `package.json`, kompilaci ani externí frameworkové závislosti. Efekt ASCII pozadí uvítací karty je vykreslen přímo přes Canvas 2D.

## 3. Spuštění a načítání zdrojových dat

JavaScript v `index.html` nastavuje relativní název datového souboru `mistrove%20zapisy.md` a načítá ho přes `fetch()`. Kód ověřuje `response.ok`, načte tělo odpovědi jako text a předá ho funkci `startBook()`.

Pro běžnou práci je vhodné otevřít projekt přes místní HTTP server, například rozšířením Live Server ve VS Code. Při otevření HTML přímo přes `file://` může prohlížeč blokovat `fetch()` místního souboru. V takovém případě aplikace zobrazí chybovou obrazovku s možností ručně vybrat soubor Markdown. Vybraný soubor se načte metodou `File.text()` a zpracuje stejnou cestou jako soubor získaný přes `fetch()`.

Pokud se načtený Markdown nepodaří rozparsovat na žádné kapitoly, aplikace také zobrazí chybovou obrazovku.

## 4. Formát obsahu a převod na webovou knihu

### 4.1 Struktura souboru Markdown

`mistrove zapisy.md` obsahuje názvy skupin a pod nimi jednotlivé kapitoly:

```markdown
### 1. Základy jazyka a práce s konzolí

# 1. Vstupy a výstupy
Obsah kapitoly...

---
```

Parser používá tyto konvence:

- Řádek `### 0. ...` až `### 3. ...` nastaví název skupiny.
- Řádek `# číslo. Název` zahajuje kapitolu.
- Text kapitoly tvoří vše za jejím nadpisem až po další nadpis kapitoly `# číslo. ...`.
- Oddělovací `---` na konci kapitoly se při extrakci odstraní.
- Číslo kapitoly určuje její skupinu: 0 patří do skupiny 0, čísla 1–17 do skupiny 1, 18–33 do skupiny 2 a čísla od 34 do skupiny 3. Název skupiny se převezme z příslušného `###`; pokud chybí, použije se `C#`.

Funkce `parseBook()` vrací pole objektů tohoto tvaru:

```js
{
  number: 1,
  title: "Vstupy a výstupy",
  group: "Základy jazyka a práce s konzolí",
  markdown: "Text kapitoly..."
}
```

Počet kapitol se počítá z tohoto pole. Celkem je v současném materiálu 38 kapitol včetně úvodu 00; samotných výukových témat je 37.

### 4.2 Vykreslení Markdownu

Funkce `renderMarkdown()` převádí obsah jedné kapitoly na HTML. Podporuje používanou podmnožinu Markdownu:

- nadpisy `##` a `###`;
- odstavce, tučné a kurzivní písmo, inline kód;
- odrážkové a číslované seznamy;
- tabulky;
- citace;
- oddělovače;
- bloky kódu ve fence blocích `` ``` ``.

Bloky označené `csharp`, `cs` nebo `c#` navíc procházejí funkcí `highlightCode()`, která přidá CSS třídy pro zvýraznění syntaxe. Ostatní bloky kódu se vykreslí jako escapovaný prostý text.

Text se před vložením do HTML escapuje funkcí `escapeHtml()`. Odkazy v inline Markdownu jsou omezeny na relativní fragmenty začínající `#` a adresy `http(s)`. Řádky začínající syrovým HTML se přeskočí; nejde o plnohodnotný CommonMark renderer.

### 4.3 Zobrazení v rozhraní

Po načtení obsahu funkce `startBook()`:

1. zavolá `parseBook()` a uloží výsledek do `chapters`;
2. nastaví počet kapitol;
3. aktualizuje ukazatel postupu;
4. vykreslí navigaci;
5. zobrazí aktuální kapitolu.

`renderNavigation()` vytváří položky postranní navigace podle skupin kapitol. Vyhledávání filtruje kapitoly podle názvu a názvu skupiny. Kliknutí na položku zavolá `selectChapter()`, změní aktivní index, překreslí navigaci i obsah a vrátí stránku na začátek.

`renderChapter()` sestaví stránku aktivní kapitoly, vloží výsledek `renderMarkdown()` a připojí ovládací prvky. Pro kapitolu 00 navíc vloží uvítací kartu s Canvas efektem. Obsah karty není součástí parseru Markdownu, ale je definovaný přímo v `index.html`.

## 5. Dokončená témata a ukládání postupu

Označení dokončení představuje dokončené téma/kapitolu, nikoli měření času stráveného studiem.

Stav dokončení se uchovává v:

```text
localStorage["csharp-book-completed-v1"]
```

Hodnota je řetězec JSON obsahující pole čísel kapitol, například:

```json
[1, 2, 5]
```

Při startu aplikace se hodnota načte, parsuje přes `JSON.parse()` a převede na `Set` s názvem `completed`. Pokud klíč ještě neexistuje nebo je uložená hodnota neplatná, aplikace začne s prázdnou množinou.

Dokončení se ovládá posuvným tlačítkem na konci stránky kapitoly. Uživatel může táhnout úchyt; po dosažení konce se stav krátce přepne do čekání a aplikace zapíše novou množinu kapitol přes `localStorage.setItem()`. Zápis proběhne před zobrazením úspěšného dokončení. Při chybě zápisu se chyba vypíše do konzole a ovládací prvek zobrazí neúspěšný stav. Již dokončené téma lze stejným ovládacím prvkem odznačit.

Po úspěšném zápisu se aktualizuje:

- počet dokončených kapitol a procentní šířka ukazatele postupu;
- označení dokončených položek v navigaci;
- stav a přístupové atributy posuvného tlačítka.

`localStorage` je lokální pro konkrétní origin a profil prohlížeče. Projekt nemá uživatelské účty ani serverovou synchronizaci, takže dokončení se automaticky nepřenáší na jiný prohlížeč, zařízení ani jiný origin. Například spuštění přes `file://` a přes `http://localhost` může používat oddělené úložiště.

Stav lze v DevTools prohlížeče zkontrolovat v **Application/Storage → Local Storage**. Pro vývojářskou konzoli lze použít:

```js
JSON.parse(localStorage.getItem("csharp-book-completed-v1") || "[]")
```

## 6. Další uložené nastavení

| Klíč | Uložená hodnota | Výchozí stav |
|---|---|---|
| `csharp-book-theme-v1` | `light`, `sepia` nebo `dark` | `sepia` |
| `csharp-book-sidebar-collapsed-v1` | řetězec `"true"` nebo `"false"` | rozbalená postranní nabídka |

Hodnoty se ukládají rovněž do `localStorage`. Volba vzhledu mění atribut `data-theme` na kořenovém elementu stránky; sbalení nabídky mění stav CSS třídy aplikace. Tyto preference nejsou propojené s postupem v lekcích.

## 7. Ostatní části aplikace

- **Navigace a hledání:** skupiny a položky se generují z pole `chapters`; filtrování probíhá lokálně bez dalšího načítání dat.
- **Kopírování kódu:** tlačítka v blocích kódu používají Clipboard API. Pokud není dostupné, aplikace zkusí kopírování přes skryté textové pole a `document.execCommand("copy")`.
- **Responzivní rozhraní:** HTML a CSS obsahují chování pro široké i úzké obrazovky, včetně mobilního otevření postranní nabídky.
- **Přístupnost:** ovládací prvky mají popisky, posuvné dokončení poskytuje `role="slider"` a stav přes `aria-*`; vybrané části aplikace reagují na klávesnici.
- **Animace:** titulky a uvítací efekt používají JavaScript/Canvas. Při `prefers-reduced-motion: reduce` se animace omezí nebo vypne.
- **Efekt karty:** Canvas 2D kreslí pozadí, světelný efekt a ASCII znaky. Jeho barvy i obsah jsou definované v JavaScriptu v `index.html`; data se z Markdownu nenačítají.

## 8. Praktické poznámky pro úpravy

- Text lekcí upravujte v `mistrove zapisy.md`; pořadí a názvy kapitol se odvozují z nadpisů, nikoli z pevného seznamu v HTML.
- Při přidání kapitoly zachovejte formát `# číslo. Název` a zařaďte ji pod odpovídající nadpis skupiny `###`.
- Čísla kapitol slouží jako identifikátory v uloženém postupu. Jejich změna může způsobit, že dříve uložené dokončení nebude odpovídat novému číslování.
- Vizuální a interaktivní logiku upravujte v `index.html`; samostatných build, test nebo dependency skriptů projekt nemá.
- Po změnách obsahu ověřte načtení přes místní server, počet kapitol, navigaci, hledání, vykreslení ukázek a ukládání dokončení.
