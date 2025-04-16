### Co je ENUM v MySQL?
- `ENUM` je datový typ pro výčet předem definovaných hodnot.

```
role ENUM('user', 'admin') NOT NULL DEFAULT 'user'
```
- To znamená, že sloupec role smí obsahovat pouze jednu z těchto hodnot:
  - 'user'
  - 'admin'
- Výhody:
  - Umožňuje omezit hodnoty jen na ty, které chceme definovat (ochrana konzistence dat).
  - Ukládá se velmi úsporně (interně jako číslo).
- Nevýhoda:
  - Pokud bychom v budoucnu přidávali další role (např. editor), musíme měnit strukturu tabulky (ALTER TABLE ...)