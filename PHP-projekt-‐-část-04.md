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

- níže uvedený kód obsahuje pouze formulář pro registraci

```html
<div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card">
                <div class="card-header bg-primary text-white text-center">
                    <h2>Registrace uživatele</h2>
                </div>
                <div class="card-body">
                    <form id="registrationForm" action="../../controllers/register.php" method="post" >
                        <div class="mb-3">
                            <label for="username" class="form-label">Uživatelské jméno:</label>
                            <input type="text" id="username" name="username" class="form-control" required>
                        </div>

                        <div class="mb-3">
                            <label for="email" class="form-label">E-mail (nepovinný):</label>
                            <input type="email" id="email" name="email" class="form-control">
                        </div>

                        <div class="mb-3">
                            <label for="name" class="form-label">Jméno (nepovinné):</label>
                            <input type="text" id="name" name="name" class="form-control">
                        </div>

                        <div class="mb-3">
                            <label for="surname" class="form-label">Příjmení (nepovinné):</label>
                            <input type="text" id="surname" name="surname" class="form-control">
                        </div>

                        <div class="mb-3">
                            <label for="password" class="form-label">Heslo:</label>
                            <input type="password" id="password" name="password" class="form-control"
                                   pattern="^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$"
                                   title="Min. 8 znaků, 1 velké písmeno a 1 číslo" required>
                        </div>

                        <div class="mb-3">
                            <label for="password_confirm" class="form-label">Potvrzení hesla:</label>
                            <input type="password" id="password_confirm" name="password_confirm" class="form-control" required>
                            <div id="passwordMatchMessage" class="form-text text-danger d-none">
                                Hesla se neshodují.
                            </div>
                        </div>

                        

                        <button type="submit" class="btn btn-success w-100">Registrovat se</button>
                    </form>
                </div>
            </div>
        </div>
    </div>
```

- JS kontrola, zda jsou hesla stejná
```js
<!-- Kontrola hesel v JS -->
<script>
    const form = document.getElementById('registrationForm');
    const password = document.getElementById('password');
    const confirm = document.getElementById('password_confirm');
    const message = document.getElementById('passwordMatchMessage');

    form.addEventListener('submit', function (e) {
        if (password.value !== confirm.value) {
            e.preventDefault();
            message.classList.remove('d-none');
        } else {
            message.classList.add('d-none');
        }
    });
</script>
```


## 4) Vytvoření modelu pro registraci `app/models/User.php`

```php
<?php

class User {
    private $db;

    public function __construct($db) {
        $this->db = $db;
    }

    public function existsByUsername($username) {
        $stmt = $this->db->prepare("SELECT id FROM users WHERE username = ?");
        $stmt->execute([$username]);
        return $stmt->fetch() !== false;
    }

    public function register($username, $email, $password_hash, $name = null, $surname = null) {
        $stmt = $this->db->prepare("
            INSERT INTO users (username, email, password_hash, name, surname)
            VALUES (?, ?, ?, ?, ?)
        ");
        return $stmt->execute([$username, $email, $password_hash, $name, $surname]);
    }
}
```


## 5) Vytvoření controlleru pro registraci `app/controllers/register.php`

```php
<?php
require_once '../models/Database.php';
require_once '../models/User.php';

session_start();

// Připojení k databázi a model
$db = (new Database())->getConnection();
$userModel = new User($db);

// Validace POST dat
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $username = trim($_POST['username']);
    $email = !empty($_POST['email']) ? trim($_POST['email']) : null;
    $name = !empty($_POST['name']) ? trim($_POST['name']) : null;
    $surname = !empty($_POST['surname']) ? trim($_POST['surname']) : null;
    $password = $_POST['password'];
    $password_confirm = $_POST['password_confirm'];

    if (empty($username) || empty($password) || empty($password_confirm)) {
        die('Vyplňte prosím všechna povinná pole.');
    }

    if ($password !== $password_confirm) {
        die('Hesla se neshodují.');
    }

    if ($userModel->existsByUsername($username)) {
        die('Uživatelské jméno je již obsazené.');
    }

    $hashedPassword = password_hash($password, PASSWORD_DEFAULT);

    if ($userModel->register($username, $email, $hashedPassword, $name, $surname)) {
        header("Location: ../views/auth/login.php");
        exit();
    } else {
        die('Registrace se nezdařila.');
    }
} else {
    die('Neplatný požadavek.');
}
```

## 6) Vytvoření frontendové stránky pro login `app/views/auth/login.php`
- následující kód obsahuje formulář pro login stránku

```html
    <div class="row justify-content-center">
        <div class="col-md-6">
            <div class="card">
                <div class="card-header bg-primary text-white text-center">
                    <h2>Přihlášení uživatele</h2>
                </div>
                <div class="card-body">
                    <form action="../../controllers/login.php" method="post">
                        <div class="mb-3">
                            <label for="username" class="form-label">Uživatelské jméno:</label>
                            <input type="text" id="username" name="username" class="form-control" required>
                        </div>

                        <div class="mb-3">
                            <label for="password" class="form-label">Heslo:</label>
                            <input type="password" id="password" name="password" class="form-control" required>
                        </div>

                        <button type="submit" class="btn btn-success w-100">Přihlásit se</button>
                    </form>
                </div>
            </div>
        </div>
    </div>
```

## 7) Úprava modelu `app/models/User.php`
- pro implementaci přihlášení uživatele je potřeba do modelu přidat metodu `findByUsername`
```php
    public function findByUsername($username) {
        $stmt = $this->db->prepare("SELECT * FROM users WHERE username = ?");
        $stmt->execute([$username]);
        return $stmt->fetch(PDO::FETCH_ASSOC);
    }
```

## 8) Controller zajišťující přihlášení `app/controllers/login.php`

```php
<?php
    require_once '../models/Database.php';
    require_once '../models/User.php';

    session_start();

    $db = (new Database())->getConnection();
    $userModel = new User($db);

    // Zpracování přihlášení
    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $username = trim($_POST['username']);
        $password = $_POST['password'];

        if (empty($username) || empty($password)) {
            die('Vyplňte prosím všechna pole.');
        }

        $user = $userModel->findByUsername($username);

        if ($user && password_verify($password, $user['password_hash'])) {
            // Úspěšné přihlášení
            $_SESSION['user_id'] = $user['id'];
            $_SESSION['username'] = $user['username'];
            $_SESSION['role'] = $user['role'];

            header("Location: ../controllers/book_list.php");
            exit();
        } else {
            die('Neplatné přihlašovací údaje.');
        }
    } else {
        die('Neplatný požadavek.');
    }
```

## 9) Úprava souboru `app\views\books\book_list.php`
- na začátek soubor je potřeba přidat zahájení session (uživatelské relace)
```php
<?php session_start(); ?>
```

- dále můžeme právě principu sessions využít např. tak že v navbaru zobrazíme `username` přihlášeného uživatele
```html
                    <ul class="navbar-nav ms-auto">
                        <?php if (isset($_SESSION['username'])): ?>
                            <li class="nav-item">
                                <span class="nav-link text-white">Přihlášen jako: <strong><?= htmlspecialchars($_SESSION['username']) ?></strong></span>
                            </li>
                            <li class="nav-item">
                                <a class="nav-link" href="../controllers/logout.php">Odhlásit se</a>
                            </li>
                        <?php else: ?>
                            <li class="nav-item">
                                <a class="nav-link" href="../views/auth/login.php">Přihlášení</a>
                            </li>
                            <li class="nav-item">
                                <a class="nav-link" href="../views/auth/register.php">Registrace</a>
                            </li>
                        <?php endif; ?>
                    </ul>
```


## 9) Controller pro odhlášení `app\controllers\logout.php`

```php
<?php
    session_start();
    session_unset();     // smaže všechny session proměnné
    session_destroy();   // zničí session

    header("Location: book_list.php");
    exit();
```


## XX) Uživatelské role v PHP

```php
$_SESSION['user_id'] = $user['id'];
$_SESSION['username'] = $user['username'];
$_SESSION['role'] = $user['role']; // 'user' nebo 'admin'
```