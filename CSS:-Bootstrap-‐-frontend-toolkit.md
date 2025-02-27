**Bootstrap - oficiální stránky**
https://getbootstrap.com/

Oficiálně se Bootstrap označuje jako "frontend toolkit", což znamená, že nejde jen o framework, ale o sadu nástrojů pro vývoj uživatelského rozhraní.

**Proč se neříká "framework"?**
Bootstrap má prvky frameworku, ale není plnohodnotným CSS frameworkem jako například Tailwind CSS. Hlavní rozdíl je v tom, že Bootstrap nabízí hotové komponenty a strukturu, zatímco Tailwind je spíše sada low-level tříd, kde si vše stavíš "od nuly".

**Bootstrap ‐ frontend toolkit = sada nástrojů, která obsahuje:**
- Komponenty – předpřipravené UI prvky
- Grid systém – rozložení stránky
- Utility classes – rychlé úpravy vzhledu
- JavaScript pluginy – interaktivní prvky
- Možnost přizpůsobení přes Sass – pokud chceme Bootstrap stylovat jinak (např. vlastní barvy apod.)

**Zásadní výhody Bootstrapu:**
- Bootstrap je jako stavebnice
  - Máme připravené kostky (komponenty), které můžeme snadno použít a upravit. Navíc je k dispozici výborná dokumentace a není problém se velmi rychle naučit, jak to vše používat.
- Bootstrap je frontend toolkit
  - Obsahuje různé nástroje (grid, komponenty, utility třídy, JS pluginy), které efektivně pomáhají s tvorbou webu.
- Bootstrap je výborný nástroj pro rychlé vytvoření efektního webu
  - Umožňuje rychle vytvořit responzivní a moderní web, aniž by vývojář musel psát spoustu vlastního CSS nebo JavaScriptu

**Nevýhody Bootstrapu:**
- Velká velikost souborů
- Uniformní vzhled ("Bootstrap look")
- Nadměrné použití tříd (Class Soup)
- Omezené možnosti přizpůsobení komponent
- Není nejvhodnější pro moderní frontend frameworky
- Možnost závislosti na Bootstrapu
  - Pokud vývojář příliš spoléhá na Bootstrap, může to omezit kreativitu a vést k tomu, že nebude znát CSS natolik dobře, aby vytvořil něco od nuly.

**Kdy Bootstrap použít a kdy ne?**
- Bootstrap je skvělý, pokud chceme rychle vytvořit responzivní web s hotovými komponentami.
- Pokud chceme vysoce přizpůsobené UI nebo pracujeme s moderními frontend frameworky, existují lepší alternativy.

---
**Příklady:**


### Navigace

`<nav class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top">`

používá Bootstrap třídy k vytvoření responzivní navigace. Každá třída má svůj specifický význam:

- `navbar`
  - **Základní třída Bootstrapu pro navigaci.**
  - Přidává výchozí styl a rozložení navigační lišty.
  - Používá se vždy při tvorbě navigace v Bootstrapu.

- `navbar-expand-lg`
  - Říká, že navigace bude rozbalovací pouze na malých obrazovkách.
  - `lg` znamená large (≥992px) → navigace bude rozbalená na velkých obrazovkách a sbalená (hamburger menu) na menších
  - Další možnosti:
    - `navbar-expand-sm` → Rozbalí se už při ≥576px.
    - `navbar-expand-md` → Rozbalí se při ≥768px.
    - `navbar-expand-xl` → Rozbalí se při ≥1200px.
    - Bez `navbar-expand-*` → Navigace bude vždy hamburger menu.

- `navbar-dark`
  - Mění barvu textu a ikon na světlou (bílé písmo).
  - Používá se pro tmavé pozadí, aby byl text viditelný.
  - Alternativně lze použít: `navbar-light` → Pro světlé pozadí (tmavé písmo).

- `bg-dark`
  - Nastavuje tmavé pozadí navigace (background-color: #343a40;).
  - Další možnosti:
    - `bg-light` → Světlé pozadí.
    - `bg-primary` → Modré pozadí.
    - `bg-danger` → Červené pozadí atd.
- `fixed-top`
  - Fixuje navigaci na vrchu stránky (i při scrollování zůstane viditelná).
  - Další možnosti:
    - `fixed-bottom` → Navigace bude přilepená dole.
    - `sticky-top` → Navigace zůstane fixovaná až po scrollování k ní (není pevně na začátku).


`<a class="navbar-brand" href="#">Bootstrap Showcase</a>`
- `class="navbar-brand"`
  - Speciální Bootstrap třída pro hlavní značku/logotyp v navigaci.
  - Automaticky nastavuje větší písmo, tučné písmo a zarovnání.
  - Pokud je uvnitř navigace (.navbar), přizpůsobí se jejímu stylu.


`<button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">`
    `<span class="navbar-toggler-icon"></span>`
`</button>`

Tento kód se používá v Bootstrap navigaci (navbar) pro rozbalovací menu na menších obrazovkách.
- třída `navbar-toggler`
  - Styluje tlačítko pro otevření/zavření hamburger menu.
- třída `navbar-toggler-icon`
  - Přidává ikonku hamburger menu (tři čárky).

- atribut `data-bs-toggle="collapse"`
  - Říká, že se po kliknutí má něco roztáhnout/sbalit.
- atribut `data-bs-target="#navbarNav"`
  - Určuje, který prvek (s ID `navbarNav`) se má rozbalit/sbalit.

`<div class="collapse navbar-collapse" id="navbarNav">`

Tento `<div>` slouží jako kontejner pro navigační menu, které se sbalí na menších obrazovkách a rozbalí po kliknutí na tlačítko hamburger menu.

- třída `collapse `
  - Bootstrap třída pro skrývání a zobrazování obsahu (menu se standardně skrývá na mobilních zařízeních).  

- třída `navbar-collapse`
  - Používá se uvnitř `.navbar` k označení části navigace, která se má sbalit na malých obrazovkách.



`<ul class="navbar-nav ms-auto">`

Tento <ul> slouží k zobrazení navigačních položek (`<li>`) v rámci Bootstrap navbaru a používá Bootstrap utility třídu pro zarovnání odkazu doprava.

- třída `navbar-nav`
  - Definuje seznam (`<ul>`) jako část navigační lišty v Bootstrap navbaru.

- třída `ms-auto`
  - Automaticky zarovná obsah doprava (margin-left: auto;).

`<li class="nav-item">`
    `<a class="nav-link" href="#buttons">Tlačítka</a>`
`</li>`

Tento kód představuje jednu navigační položku (`<li>`) v rámci Bootstrap navbaru. Každá položka obsahuje odkaz (<a>), který se chová jako navigační tlačítko.


- třída `nav-item`
  - Označuje `<li>` jako navigační položku v rámci navbaru.

- třída `nav-link`
  - Styluje `<a>` jako navigační odkaz podle Bootstrap stylů.

### Container
`<div class="container">`

V Bootstrapu je container klíčová třída, která slouží k zarovnání a správnému rozložení obsahu na stránce.

Co dělá?
- Nastavuje maximální šířku stránky podle velikosti obrazovky.
- Automaticky přidává vodorovné okraje (marginy) pro zarovnání obsahu doprostřed.

- Používá se jako hlavní obalový prvek pro rozvržení stránky.

- `container` → Maximální šířka se mění podle velikosti obrazovky.
- `container-fluid` → Vždy 100% šířky, nikdy neomezený.
- `container-{breakpoint}` → Kombinace obou – fluidní do určité velikosti, pak fixní.

 
