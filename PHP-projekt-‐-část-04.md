## Uživatelské role
| **Role**               | **Akce**                                                |
|------------------------|---------------------------------------------------------|
| Nepřihlášený           | Vidí výpis knih, ale nemůže nic přidávat ani upravovat  |
| Přihlášený uživatel    | Může přidávat a upravovat/smazat jen svoje knihy        |
| Admin                  | Může upravovat/smazat všechny knihy                     |

Co nás čeká:
- Vytvořit registrační a přihlašovací formulář

- Zavést session + auth.php pro kontrolu přihlášení

- Upravovat výpisy a operace (edit/delete) podle přihlášeného uživatele a jeho role

- Přidat tabulku a výpis komentářů

## Struktura souborů souvisejících s uživatelskými rolemi
```
app/
├── controllers/
│   ├── register.php
│   ├── login.php
│   └── logout.php
├── models/
│   └── User.php
├── views/
│   └── auth/
│       ├── register.php
│       └── login.php
```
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


## 2) Úprava tabulky `books` - zatím toto přeskočíme
- chceme do tabulky `books` přidat sloupec `user_id`, abychom mohli ke knize ukládat, který uživatel záznam s knihou vytvořil

```sql
ALTER TABLE books
ADD COLUMN user_id INT NOT NULL,
ADD CONSTRAINT fk_books_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE;
```

### Vysvětlení `ADD CONSTRAINT fk_books_user FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE`
- Tento řádek vytvoří cizí klíč `user_id` v tabulce `books`, který odkazuje na `id` v tabulce `users`, a zajistí, že když se uživatel smaže, smažou se i jeho knihy.

- `ADD CONSTRAINT fk_books_user`
  - Přidáváme pojmenované omezení (constraint).
  - `fk_books_user` je název tohoto cizího klíče (můžeme ho pojmenovat jakkoli)
- `FOREIGN KEY (user_id)`
  - Říkáme, že sloupec `user_id` v tabulce `books` je cizí klíč.
  - Ukazuje na jinou tabulku (v tomto případě `users`).
- `REFERENCES users(id)`
  - Cizí klíč odkazuje na sloupec `id` v tabulce `users`.
  - Tím vzniká propojení: každá kniha je přiřazena nějakému uživateli.
- `ON DELETE CASCADE`
  - Pokud se uživatel (z tabulky `users`) smaže, pak se automaticky smažou všechny jeho knihy v tabulce books.

## 3) Vytvoření frontendové stránky pro registraci `app/views/auth/register.php`

```html
zde bude kód
```

## 4) Vytvoření modelu pro registraci `app/models/User.php`

```php
zde bude kód
```


## 5) Vytvoření controlleru pro registraci `app/controllers/register.php`

```php
zde bude kód
```

## 6) Vytvoření frontendové stránky pro login `app/views/auth/login.php`

```html
zde bude kód
```

## 7) Úprava modelu `app/models/User.php`

```php
zde bude kód
```

## 8) Controller zajišťující přihlášení `app/controllers/login.php`

```php
zde bude kód
```




## XX) Uživatelské role v PHP

```php
$_SESSION['user_id'] = $user['id'];
$_SESSION['username'] = $user['username'];
$_SESSION['role'] = $user['role']; // 'user' nebo 'admin'
```