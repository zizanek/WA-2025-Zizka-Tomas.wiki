# PHP Sessions
- [Odkaz: PHP Sessions](https://www.w3schools.com/php/php_sessions.asp)
- [Odkaz: Session Handling](https://www.php.net/manual/en/book.session.php)
- [Odkaz: Sessions - serverové cookies v PHP](https://php.baraja.cz/sessions)

## 1. Co je session?
Session (česky *sezení* nebo spíše *relace*) je mechanismus, jak **uchovávat data mezi jednotlivými HTTP požadavky**. PHP session umožňuje např. udržet informaci o tom, že je uživatel přihlášen, aniž by se musela přenášet v každém požadavku znovu.

## 2. Jak session funguje?
- Při prvním požadavku PHP vygeneruje **unikátní ID relace** (např. `PHPSESSID`).
  - Když poprvé spustíme `session_start()` v PHP, automaticky se:
    - vygeneruje unikátní ID sezení (náhodný řetězec),
    - toto ID se uloží do cookie v prohlížeči pod názvem PHPSESSID,
    - a zároveň PHP na serveru vytvoří soubor (např. sess_abc123...), kde uchovává data relace.  
- Toto ID se uloží do **cookie** v prohlížeči.
- PHP na serveru vytvoří soubor, ve kterém ukládá data spojená s tímto ID.
- Při dalším požadavku prohlížeč pošle ID zpět a PHP tak ví, komu session patří.

## 3. Rozdíl mezi session a cookie
| Vlastnost | Session (uživatelská relace) | Cookie |
|---|---|---|
| **Uložení dat**      | Na serveru                                             | V prohlížeči uživatele (na straně klienta)                  |
| **Bezpečnost**       | Bezpečnější – uživatel nevidí obsah                   | Méně bezpečné – obsah může být čitelný a upravitelný |
| **Identifikátor**    | PHP vygeneruje `PHPSESSID` a uloží ho do cookie       | Název a hodnota cookie nastavuješ ty                 |
| **Trvání**           | Trvá do zavření prohlížeče nebo zrušení `session`     | Může trvat i dny/týdny (dle nastavené expirace)      |
| **Velikost dat**     | Není výrazně omezeno (uloženo na serveru)             | Omezeno – typicky cca 4 KB                          |
| **Použití**          | Přihlášení, nákupní košík, dočasná data               | Zapamatování preferencí, jazyka, přihlášení „napořád“ |



**Shrnutí:**
- **Session** používáme, když nechceme, aby uživatel mohl vidět nebo upravovat uložená data. Typicky pro přihlášení.
- **Cookie** se hodí pro méně citlivé informace, které mají zůstat dostupné i po zavření prohlížeče.
- V praxi se často kombinují – např. PHP session si sama uloží do cookie jen session ID a všechna data pak spravuje bezpečně na serveru.

## 4. Základní použití

```php
<?php
session_start(); // vždy na začátku skriptu

// Uložení hodnoty
$_SESSION['username'] = 'honza';

// Čtení hodnoty a zobrazení
echo $_SESSION['username'];

// Odstranění konkrétní proměnné
unset($_SESSION['username']);

// Zrušení celé session (např. při odhlášení)
session_destroy();
?>
```


## 5. Praktické použití
Uložení informací o přihlášení:
```php
$_SESSION['user_id'] = $user['id'];
$_SESSION['role'] = $user['role'];
```

Kontrola přihlášení:
```php
if (!isset($_SESSION['user_id'])) {
    header("Location: login.php");
    exit();
}
```

## 6. Bezpečnostní tipy
- Vždy používáme `session_start()` před výstupem HTML.
- Po přihlášení lze zavolat `session_regenerate_id(true)` – tím se vytvoří nové ID a chráníme se proti session hijackingu.
```php
session_start();

// Po ověření uživatele
if ($loginIsValid) {
    session_regenerate_id(true); // Bezpečný způsob změny Session ID
    $_SESSION['user_id'] = $user['id'];
}
```
- Chráníme si přístup k citlivým session proměnným (user_id, role).
- Nepřenášíme session ID v URL – používáme výhradně cookies.