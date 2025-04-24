### výpis Session ID

Pokud do jakékoli stránky přidáme
```php
session_start();
echo 'Session ID: ' . session_id();
```
vypíše se nám `PHPSESSID`. 


### metoda `session_regenerate_id`
Po přihlášení lze zavolat `session_regenerate_id(true)` – tím se vytvoří nové ID ochrana proti **session hijackingu**.
```php
echo 'Session ID: ' . session_id();
session_regenerate_id(true);
echo 'New Session ID: ' . session_id();
```