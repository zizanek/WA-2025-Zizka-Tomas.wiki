### Přehled CSS pseudo-tříd (pokročilejší)

| Pseudo-třída     | Popis                                                                 | Příklad                                   | Co dělá                                                                 |
|------------------|------------------------------------------------------------------------|-------------------------------------------|--------------------------------------------------------------------------|
| `:not(sel)`      | Vybere všechny prvky, **které neodpovídají** selektoru `sel`.         | `li:not(.active)`                         | Všechny `<li>`, které **nemají** třídu `.active`.                        |
| `:is(sel1, sel2)`| Zkrácený zápis pro více selektorů s **nižší specificitou**.           | `:is(h1, h2, h3).highlight`               | Nadpisy H1–H3 s třídou `.highlight`.                                     |
| `:where(sel)`    | Funguje jako `:is()`, ale **nepřidává žádnou specificitu**.           | `:where(nav a, footer a)`                | Odkazy v `<nav>` a `<footer>`, snadno přepíšeš jinými styly.            |
| `:has(sel)`      | Vybere prvek, **který obsahuje** selektor `sel`. *(⚠ Podpora nová)*   | `div:has(img)`                            | Všechny `<div>`, které obsahují `<img>`.                                 |
| `:first-child`   | Vybere **první dítě** svého rodiče.                                   | `li:first-child`                          | První `<li>` v seznamu.                                                  |
| `:last-child`    | Vybere **poslední dítě** svého rodiče.                                | `li:last-child`                           | Poslední `<li>` v seznamu.                                               |
| `:nth-child(n)`  | Vybere **n-té dítě** svého rodiče.                                    | `tr:nth-child(odd)`                       | Každý lichý řádek tabulky.                                               |
| `:nth-of-type(n)`| Vybere **n-tý prvek daného typu** mezi sourozenci.                    | `p:nth-of-type(2)`                        | Druhý `<p>` mezi sourozenci stejného typu.                               |
| `:empty`         | Vybere prvek, který **nemá žádné potomky ani text**.                  | `div:empty`                               | Např. `<div></div>`, ale ne `<div> </div>` (mezera už se počítá).        |
| `:focus-within`  | Aktivuje se, když **potomek** elementu získá focus.                   | `form:focus-within`                       | Styluje `form`, když je aktivní nějaký jeho input.                       |



### Přehled CSS kombinátorů

| Kombinátor | Název                          | Popis                                                                 | Příklad                              | Co vybere                                                          |
|------------|--------------------------------|-----------------------------------------------------------------------|--------------------------------------|---------------------------------------------------------------------|
| ` ` (mezera) | Potomek (descendant)          | Vybere **všechny potomky** daného selektoru, v libovolné hloubce.    | `div p`                              | Všechny `<p>` uvnitř `<div>`, i zanořené.                           |
| `>`        | Přímý potomek (child)          | Vybere **pouze přímé děti** rodiče.                                  | `ul > li`                            | `<li>`, které jsou **přímo** v `<ul>`.                             |
| `+`        | Sousledný sourozenec (adjacent)| Vybere prvek, který **hned následuje** po daném elementu.            | `h1 + p`                             | První `<p>`, který je **hned za** `<h1>`.                          |
| `~`        | Obecný sourozenec (general sibling) | Vybere **všechny sourozence** následující po daném elementu.   | `h2 ~ p`                             | Všechny `<p>` po `<h2>` ve **stejném rodiči**.                     |

---

### Kombinace s pseudo-třídami

| Příklad                                 | Význam                                                                 |
|----------------------------------------|------------------------------------------------------------------------|
| `ul > li:not(:last-child)`             | Přímé `<li>` kromě posledního.                                         |
| `form > label + input:focus`           | Input, který je **hned po** labelu a má focus.                         |
| `section > div > p:first-child`        | První `<p>` uvnitř `<div>` uvnitř `<section>`.                         |
