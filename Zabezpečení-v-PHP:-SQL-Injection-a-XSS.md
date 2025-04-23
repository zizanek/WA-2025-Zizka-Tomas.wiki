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
Používá se znak **`?`** (otazník) místo konkrétního názvu sloupce – hodí se pro jednodušší dotazy, kde nezáleží na názvech parametrů.

Vytvoříme soubor `app/views/auth/register_secure_v01.php` s následujícím kódem:
```php
<?php
    require_once '../../models/Database.php';

    $db = (new Database())->getConnection();

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $username = $_POST['username'];

        // BEZPEČNÁ VERZE – připravený dotaz s anonymním placeholderem
        $sql = "INSERT INTO users_demo (username) VALUES (?)";

        try {
            $stmt = $db->prepare($sql);
            $stmt->execute([$username]);
            echo "<div style='color:green;'>Uživatelské jméno uloženo (BEZPEČNĚ)</div>";
        } catch (PDOException $e) {
            echo "<div style='color:red;'>Výjimka: " . $e->getMessage() . "</div>";
        }
    }
?>

<h2>Bezpečný formulář – demo bez SQL injection (v01)</h2>
<p><strong>Zkuste zadat do pole:</strong><br>
<code>test'); DROP TABLE demo_users; --</code><br>
Výsledkem bude pouze vložení jména jako text, tabulka zůstane nedotčena.</p>

<form method="post">
    <label>Uživatelské jméno:</label><br>
    <input type="text" name="username"><br><br>
    <button type="submit">Zaregistrovat</button>
</form>
```

#### 2.3.2 Bezpečná verze s použitím **pojmenovaných placeholderů**
Používá se pojmenovaný placeholder, který následuje za znakem dvojtečky **`:nazev`** – je přehlednější, obzvlášť při více parametrech.

Vytvoříme soubor `app/views/auth/register_secure_v02.php` s následujícím kódem:
```php
<?php
    require_once '../../models/Database.php';

    $db = (new Database())->getConnection();

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $username = $_POST['username'];

        // BEZPEČNÁ VERZE – připravený dotaz s pojmenovaným placeholderem
        $sql = "INSERT INTO users_demo (username) VALUES (:username)";

        try {
            $stmt = $db->prepare($sql);
            $stmt->execute(['username' => $username]);
            echo "<div style='color:green;'>Uživatelské jméno uloženo (BEZPEČNĚ – pojmenovaný placeholder)</div>";
        } catch (PDOException $e) {
            echo "<div style='color:red;'>Výjimka: " . $e->getMessage() . "</div>";
        }
    }
?>

<h2>Bezpečný formulář – demo bez SQL injection (v02)</h2>
<p><strong>Zkuste zadat do pole:</strong><br>
<code>test'); DROP TABLE demo_users; --</code><br>
Vstup bude uložen jako text, bez ohrožení databáze.</p>

<form method="post">
    <label>Uživatelské jméno:</label><br>
    <input type="text" name="username"><br><br>
    <button type="submit">Zaregistrovat</button>
</form>
```

#### 2.3.3 Jak fungují připravené SQL dotazy (prepared statements)
- Připravené SQL dotazy (anglicky *prepared statements*) jsou technikou, která odděluje strukturu SQL příkazu od samotných dat. To zvyšuje bezpečnost aplikace a chrání ji před útoky typu SQL injection.
- Místo toho, aby byl vstup od uživatele vkládán přímo do SQL dotazu jako text, použijeme tzv. „zástupce“ (placeholdery), například `?` nebo `:username`.
- Uživatel může zadat jakýkoliv text (včetně `'`, `;`, nebo `DROP TABLE`), ale tyto znaky nemají žádný vliv na strukturu dotazu.
- Databáze považuje hodnoty pouze za data, nikoliv za kód.
- Prepared statements automaticky escapují nebezpečné znaky a zabrání jejich zneužití. Jsou podporovány téměř všemi databázemi a jsou standardní součástí PDO v PHP.
  - **Escapování** znamená, že určité znaky, které by mohly být nebezpečné nebo mít speciální význam (např. `'`, `"`, `;`, nebo `--`), jsou převedeny na neškodnou podobu, aby je databáze nevnímala jako součást příkazu, ale jen jako obyčejný text.
  - V PHP s PDO se o escapování postará automaticky metoda `prepare()`, takže vývojář se nemusí starat o speciální znaky — a aplikace je bezpečnější.
- Používání `prepare()` a `execute()` je jednoduchý a účinný způsob, jak ochránit webové aplikace před SQL injection. 


### 2.4 Jak zjistit oprávnění DB uživatele
Každé připojení k databázi probíhá pod určitým uživatelským účtem (např. `root`, `app_user`, `student_aplikace` apod.). Tento účet může mít různá oprávnění – například právo číst data, zapisovat, nebo dokonce mazat tabulky.

Zjištění oprávnění je důležité pro **zabezpečení databáze**, zejména pokud do aplikace zadává data i veřejný uživatel.

#### 2.4.1 Jak zjistit oprávnění přihlášeného uživatele
Příkazem v MySQL/MariaDB:
```sql
SHOW GRANTS;
```
Poznámka: zobrazí se pouze oprávnění aktuálně přihlášeného uživatele.

V našem případě se zobrazí např.
```sql
GRANT ALL PRIVILEGES ON *.* TO `root`@`localhost` 
```
- „Uděluje všechna oprávnění (ALL PRIVILEGES) ke všem databázím a všem tabulkám (*.*) uživateli `root`, který se připojuje z `localhost`.“

#### 2.4.2 Proč je to důležité v kontextu SQL injection?
I když má aplikace chybu (např. zranitelnost typu SQL injection), `škody budou výrazně omezené`, pokud má databázový uživatel pouze minimální oprávnění.

**Příklad:**
- Pokud útočník zneužije SQL injection a DB uživatel **má právo** `DROP`, může smazat tabulku.
- Pokud však DB uživatel **nemá právo** `DROP`, příkaz selže a data zůstanou zachována.

**Doporučení:**
- V produkční aplikaci nikdy nepoužívat uživatele `root`.
- Vytvořit si speciálního databázového uživatele s co nejmenšími oprávněními.
- Pravidelně kontrolovat oprávnění pomocí `SHOW GRANTS;`.

#### 2.4.3 Ukázka: Vytvoření omezeného uživatele v MySQL
Pokud nechceme, aby aplikace přistupovala k databázi jako `root`, vytvoříme si vlastního uživatele s omezenými právy, například `app_user`.

1) Spustíme phpMyAdmin
2) Vytvoříme nového uživatele:
```sql
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'tajneheslo';
```
3) Udělíme pouze základní oprávnění (např. jen čtení a zápis):
```sql
GRANT SELECT, INSERT, UPDATE ON moje_databaze.* TO 'app_user'@'localhost';
```
Tím zajistíme, že `app_user` může pracovat pouze s databází `moje_databaze` a nemůže např. mazat tabulky nebo přidávat nové uživatele.

4) Aplikujeme změny:
```sql
FLUSH PRIVILEGES;
```
Takto připravený účet `app_user` je připraven pro reálný provoz bezpečného přístupu k databázi.

5) Pokud bychom se rozhodli uživateli 'app_user' ještě **přidělit** právo mazat data z tabulek
```sql
GRANT DELETE ON moje_databaze.* TO 'app_user'@'localhost';
```

6) Naopak, pokud bychom se rozhodli uživateli 'app_user' **odebrat** právo mazat data z tabulek
```sql
REVOKE DELETE ON moje_databaze.* FROM 'app_user'@'localhost';
```

7) Zobrazení tabulky **`mysql.user`**, kde jsou oprávnění uložená
```sql
SELECT * FROM mysql.user;
```

8) Další příkazy - vyzkoušejte

Následující dotaz zobrazí:
- ke kterým databázím (Db) má uživatel přístup,
- z jakého hostitele (Host),
- a jaká konkrétní oprávnění (SELECT, INSERT, …) uživatel má.
```sql
SELECT Db, Host, User, Select_priv, Insert_priv, Update_priv, Delete_priv
FROM mysql.db
WHERE User = 'app_user';
```

```sql
SHOW GRANTS FOR 'app_user'@'localhost';
```

```sql
SHOW GRANTS FOR CURRENT_USER();
```

```sql
SELECT * FROM information_schema.SCHEMA_PRIVILEGES WHERE GRANTEE LIKE "'app_user'%";
```

```sql
SELECT User, Host FROM mysql.user WHERE User = 'app_user';
```

```sql
SELECT * FROM mysql.db WHERE User = 'app_user';
```




9) Smazání uživatele v MySQL
Obecně:
```sql
DROP USER 'user_name'@'host';
```

Příklad:
```sql
DROP USER 'app_user'@'localhost';
```

**Shrnutí:**
- Omezený uživatel = vyšší bezpečnost.
- Pokud dojde k útoku (např. SQL injection), rozsah škod bude mnohem menší.
- Aplikace v produkčním režimu by nikdy neměla používat superuživatele typu **root**.


## 3) Ochrana proti XSS (Cross-site scripting)

### 3.1 Co je XSS a jak může vypadat útok
**XSS (Cross-site Scripting)** je typ útoku, při kterém útočník vloží do webové stránky škodlivý JavaScriptový kód. Tento kód se následně spustí v prohlížeči jiného uživatele – například při zobrazení komentáře, názvu knihy, atd.

XSS využívá toho, že webová stránka:
- **zobrazí uživatelský vstup bez kontroly (escapování)**,
- a **prohlížeč ho vykoná jako běžný kód**.

Pokud tento řetězec obsahující nějaký funkční JS kód vložíme např. do komentáře nebo názvu knihy, může:
- spustit popup (alert)
- odcizit cookie pomocí document.cookie
- přesměrovat uživatele na škodlivou stránku
- nebo vložit "phishing" formulář

**Řešení a doporučení:**
- Při výpisu do HTML vždy používat **`htmlspecialchars()`**
- Ve formulářích kontrolujte délku a formát vstupu.
- Na složitější výpisy (např. do atributů, URL atd.) existují další bezpečnostní techniky. Např:
  - `htmlspecialchars($value, ENT_QUOTES)`
    - zajistí escapování i jednoduchých a dvojitých uvozovek – důležité např. pro `value="..."`
  - `urlencode()` nebo `rawurlencode()`
    - zabrání vložení škodlivých znaků jako `?`, `&`, `"` nebo `javascript:`
  - `json_encode($value)`
    - např. v `<script>var name = <?= json_encode($name) ?>;</script>` 
    - zajistí bezpečný převod i u nebezpečných znaků jako uvozovky, zpětná lomítka atd.

### 3.2 Ukázka výpisu **bez `htmlspecialchars()`**
Vytvořte si soubor `app\views\xss-ukazky\xss_insecure.php` s kódem:
```html
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <title>XSS zranitelná verze</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<div class="container mt-5">
    <h2 class="text-danger">Zranitelná verze</h2>
    <p><strong>Zkuste zadat:</strong> <code>&lt;script&gt;alert('XSS')&lt;/script&gt;</code></p>

    <form method="post">
        <div class="mb-3">
            <label for="comment" class="form-label">Komentář:</label>
            <textarea name="comment" id="comment" class="form-control" rows="3"><?= $comment ?></textarea>
        </div>
        <button type="submit" class="btn btn-danger">Odeslat</button>
    </form>

    <?php if ($comment): ?>
        <h4 class="mt-4">Výpis komentáře:</h4>
        <div class="border p-3 bg-white"><?= $comment ?></div>
    <?php endif; ?>
</div>

</body>
</html>
```


### 3.3 Ukázka bezpečného výpisu **s `htmlspecialchars()`**
Vytvořte si soubor `app\views\xss-ukazky\xss_secure.php` s kódem:
```html
<?php
$comment = $_POST['comment'] ?? '';
?>

<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <title>XSS bezpečná verze</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">

<div class="container mt-5">
    <h2 class="text-success">Bezpečná verze s <code>htmlspecialchars()</code></h2>
    <p><strong>Zkuste zadat:</strong> <code>&lt;script&gt;alert('XSS')&lt;/script&gt;</code></p>

    <form method="post">
        <div class="mb-3">
            <label for="comment" class="form-label">Komentář:</label>
            <textarea name="comment" id="comment" class="form-control" rows="3"><?= htmlspecialchars($comment) ?></textarea>
        </div>
        <button type="submit" class="btn btn-success">Odeslat</button>
    </form>

    <?php if ($comment): ?>
        <h4 class="mt-4">Výpis komentáře:</h4>
        <div class="border p-3 bg-white"><?= htmlspecialchars($comment) ?></div>
    <?php endif; ?>
</div>

</body>
</html>
```



