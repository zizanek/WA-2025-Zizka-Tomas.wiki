# Průvodce CSS jednotkami

## 1) Úvod do jednotek v CSS
Jednotky v CSS určují, **jak velké budou prvky na stránce**. Správná volba jednotky je klíčová pro **responzivitu, přístupnost a konzistenci designu**.

CSS jednotky lze rozdělit na **absolutní** a **relativní**:

- **Absolutní jednotky** – pevné, vždy stejné (např. `px`, `cm`).
- **Relativní jednotky** – mění se podle kontextu (např. `%`, `em`, `rem`, `vw`, `vh`).

## 2) Jednotky vhodné pro text
Pro textové prvky je důležité zajistit **čitelnost a škálovatelnost**. Doporučené jednotky:

| Jednotka | Popis |
|----------|-------|
| `px` | Pevná velikost, nevhodná pro škálování. |
| `rem` | Relativní k výchozí velikosti `html` (doporučeno). Jednotka **rem** v CSS znamená „root em“. Jedná se o relativní měrnou jednotku, která je vztažena k velikosti písma kořenového prvku. Jeden `rem` se rovná velikosti písma kořenového prvku. Kořenový prvek má v mnoha prohlížečích výchozí velikost `16px`, takže `1rem` se rovná `16px`. |
| `em` | Relativní k rodičovskému prvku, vhodné pro tlačítka a komponenty. Podobně jako `rem` je `em` relativní měrnou jednotkou. Na rozdíl od `rem` je však `em` relativní vůči velikosti písma nadřazeného prvku nebo velikosti písma nejbližšího nadřazeného prvku **s definovanou velikostí písma**.|
| `%` | Méně časté, ale možné pro relativní změny textu. |

**Příklad:**
```css
html { font-size: 16px; }
h1 { font-size: 2rem; }  /* 32px */
button { font-size: 1.2em; } /* Relativní k rodiči */
```

---

## 3) Jednotky vhodné pro šířky a layouty
Pro responzivní layouty jsou nejvhodnější **procenta a viewportové jednotky**:

| Jednotka | Popis |
|----------|-------|
| `px` | Pevná velikost, omezená flexibilita. |
| `%` | Relativní k rodiči, vhodné pro flexibilní layouty. Procenta jsou relativní jednotky, které vykreslují prvek relativně k velikosti jeho rodičovského prvku. Slouží jako procentuální podíl svého obalujícího bloku a vždy se vztahují k nejbližšímu rodiči. |
| `vw` | Relativní k šířce okna (viewport width). |
| `vh` | Relativní k výšce okna (viewport height). |
| `min-width`, `max-width` | Omezují velikost prvků pro lepší kontrolu. |

**Příklad:**
```css
.container { width: 80%; max-width: 1200px; }
.full-width { width: 100vw; height: 50vh; }
```

---

## 4) Jednotky vhodné pro výšku prvků
| Jednotka | Popis |
|----------|-------|
| `px` | Pevná výška, problematická pro responzivitu. |
| `%` | Relativní k rodiči (pokud má výšku). |
| `vh` | Výška podle viewportu, ideální pro fullscreen sekce. |
| `min-height`, `max-height` | Dobré pro kontrolu roztažitelnosti prvku. |

**Příklad:**
```css
.hero { height: 100vh; }
.flex-item { min-height: 200px; max-height: 500px; }
```

---

## 5) Jednotky vhodné pro mezery (margin, padding, gap)
| Jednotka | Popis |
|----------|-------|
| `px` | Pevné mezery, neflexibilní. |
| `em` | Relativní k velikosti písma, skvělé pro paddingy. |
| `rem` | Relativní k celému layoutu, konzistentní napříč prvky. |
| `%` | Flexibilní mezery, ale méně používané. |

**Příklad:**
```css
button { padding: 0.5em 1em; } /* Škáluje s font-size tlačítka */
.container { margin: 5%; } /* Relativní mezery */
```

---

## 6) Moderní přístupy k CSS jednotkám
### Použití `clamp()`, `min()`, `max()`
Pro **lepší škálování** lze kombinovat pevné a flexibilní jednotky:
```css
h1 { font-size: clamp(1.5rem, 2vw, 3rem); }
```
- **min:** nikdy nebude menší než `1.5rem`.
- **preferred:** roste podle viewportu (`2vw`).
- **max:** nikdy nebude větší než `3rem`.

Bližší vysvětlení: 
- Velikost písma `<h1>` se bude dynamicky měnit, ale bude mít minimální a maximální hranice.
- Funkce `clamp(min, preferred, max)` nastaví škálovatelnou hodnotu mezi třemi limity:

| Argument | Co znamená | Vysvětlení | Chování |
|--------|-------|-------|-------|
| 1.5rem | Minimální velikost | Písmo nebude menší než 1.5rem (např. 24px, pokud html { font-size: 16px; }). | Pokud je šířka okna malá (např. na mobilu), písmo bude alespoň 1.5rem. |
| 2vw | Doporučená velikost | Velikost textu je primárně určena viewport width (2 % šířky okna). | Pokud je šířka okna střední, velikost písma bude 2vw (např. 2 % šířky okna). |
| 3rem | Maximální velikost | Písmo nebude větší než 3rem (např. 48px). | Pokud je šířka okna velká (např. na širokém monitoru), písmo nepřekročí 3rem. | 





### 📌 Proč Tailwind CSS používá `rem`?
Tailwind CSS **standardně používá `rem`** místo `px`, aby zajistil **lepší přístupnost** a možnost **úprav velikosti v prohlížeči**.

```js
module.exports = {
  theme: {
    extend: {
      fontSize: {
        base: '18px', // Nyní 1rem = 18px
      },
    },
  },
};
```

## 7) Praktické příklady a cvičení
### Příklad 1: Převod pevného designu na responzivní
❌ **Špatně:**
```css
.container { width: 800px; height: 400px; font-size: 16px; }
```
✅ **Správně:**
```css
.container { width: 80%; max-width: 1200px; font-size: 1rem; }
```

### Příklad 2: Použití `clamp()` místo pevné velikosti
❌ **Špatně:**
```css
h1 { font-size: 24px; }
```
```css
h1 { font-size: clamp(1.5rem, 28px, 2.5rem); }
```


✅ **Správně:**
```css
h1 { font-size: clamp(1.5rem, 2vw, 2.5rem); }
```
---

## Shrnutí nejlepšího použití jednotek
| Použití | Doporučené jednotky | Poznámka |
|---------|---------------------|----------|
| **Text** | `rem` | Nejlepší pro konzistentní velikost. |
| **Tlačítka** | `em` | Zajišťuje škálování s rodičem. |
| **Layouty** | `%`, `vw` | Responzivní šířka a výška. |
| **Mezery** | `em`, `rem` | Relativní padding/margin. |
| **Responzivní prvky** | `clamp()`, `min()`, `max()` | Dynamické škálování. |

## 8) Doporučené odkazy

**Užitečné odkazy:**
- https://www.w3schools.com/cssref/css_units.php
- https://www.freecodecamp.org/news/css-units-when-to-use-each-one/


