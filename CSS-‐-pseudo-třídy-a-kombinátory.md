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
