# PHP Sessions
- [Odkaz: PHP Sessions](https://www.w3schools.com/php/php_sessions.asp)
- [Odkaz: Session Handling](https://www.php.net/manual/en/book.session.php)
- [Odkaz: Sessions - serverové cookies v PHP](https://php.baraja.cz/sessions)

## 1. Co je session?
Session (česky *sezení* nebo spíše *relace*) je mechanismus, jak **uchovávat data mezi jednotlivými HTTP požadavky**. PHP session umožňuje např. udržet informaci o tom, že je uživatel přihlášen, aniž by se musela přenášet v každém požadavku znovu.

## 2. Jak session funguje?


## 3. Základní použití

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
