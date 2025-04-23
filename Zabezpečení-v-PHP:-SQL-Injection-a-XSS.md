# Bezpečnostní prvky v našem PHP projektu

1) Úvod
2) Ochrana proti SQL injection
3) Ochrana proti XSS (Cross-site scripting)

## 1) Úvod

Bezpečnost je jedním z nejdůležitějších aspektů při tvorbě webových aplikací. I zdánlivě malá zranitelnost může vést k úniku dat, nefunkčnosti systému nebo zneužití cizích účtů.

Při vývoji v jazyce PHP je potřeba věnovat pozornost zejména dvěma oblastem:

- **SQL Injection** – nebezpečí, kdy útočník vkládá škodlivý SQL kód místo vstupu
- **XSS (Cross-site scripting)** – útok, kdy útočník vloží škodlivý JavaScript do stránky, která ho následně vykoná

Na našem školním projektu s knihovnou si ukážeme, jak takové útoky fungují, a hlavně, **jak jim účinně předcházet pomocí jednoduchých a doporučených technik**.

> Tento dokument slouží jako shrnutí bezpečnostních principů, které už ve své aplikaci využíváme – a které budete potřebovat i při vlastních projektech (např. blog nebo e-shop).


## 2) Ochrana proti SQL injection

### 2.1 Co je SQL injection a proč je nebezpečná
**SQL injection** je útok, při kterém útočník zneužije nedostatečně ošetřený vstup a vloží do něj škodlivý SQL kód. Tím může například:

- získat citlivá data z databáze,
- obejít přihlášení,
- smazat nebo upravit tabulky v databázi.


### 2.2 Ukázka špatného kódu (bez prepare) - nechráněný vstup

Vytvoříme si tabulku `users_demo`
```sql
CREATE TABLE users_demo (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255)
);
```

Vytvoříme soubor `app/views/auth/register_insecure.php` s následujícím kódem:
```php
<?php
    require_once '../../models/Database.php';

    $db = (new Database())->getConnection();

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $username = $_POST['username'];

        // VULNERABLE SQL (špatně)
        $sql = "INSERT INTO users_demo (username) VALUES ('$username')";

        try {
            $db->exec($sql);
            echo "<div style='color:green;'>Uživatelské jméno uloženo (NECHRÁNĚNO)</div>";
        } catch (PDOException $e) {
            echo "<div style='color:red;'>Výjimka: " . $e->getMessage() . "</div>";
        }
    }
?>

<h2>Zranitelný formulář – demo SQL injection</h2>
<p><strong>Zkuste zadat do pole:</strong><br>
<code>test'); DROP TABLE demo_users; --</code></p>

<form method="post">
    <label>Uživatelské jméno:</label><br>
    <input type="text" name="username"><br><br>
    <button type="submit">Zaregistrovat</button>
</form>
```

do pole `Uživatelské jméno:` vložte tento kód: 

```sql
test'); DROP TABLE users_demo; --
```

Tím vznikne následující dotaz, který smaže tabulku `users_demo` z DB

```sql
INSERT INTO demo_users (username) VALUES ('test'); DROP TABLE users_demo; --')
```




### 2.3 Ukázka správného kódu (s prepare a execute)

#### 2.3.1 Bezpečná verze s použitím **anonymních placeholderů** 
Používá se znak **`?`** místo konkrétního názvu sloupce – hodí se pro jednodušší dotazy, kde nezáleží na názvech parametrů.

Vytvoříme soubor `app/views/auth/register_secure_v01.php` s následujícím kódem:
```php
```

#### 2.3.2 Bezpečná verze s použitím pojmenovaných placeholderů
Vytvoříme soubor `app/views/auth/register_secure_v02.php` s následujícím kódem:
```php
```



Praktický útok, který by mohl smazat tabulku

Jak zjistit oprávnění DB uživatele

## 3) Ochrana proti XSS (Cross-site scripting)
Co je XSS a jak může vypadat útok

Ukázka výpisu bez htmlspecialchars()

Ukázka bezpečného výpisu s htmlspecialchars()

Praktické zadání: Nech studenty zapsat <script> do pole

