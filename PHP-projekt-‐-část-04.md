## 1) Vytvoření tabulky `users`

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) DEFAULT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role ENUM('user', 'admin') NOT NULL DEFAULT 'user',
    name VARCHAR(100) DEFAULT NULL,
    surname VARCHAR(100) DEFAULT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NULL DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP
);
```


### Co je `ENUM` v MySQL?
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


## 2) Úprava tabulky `books`