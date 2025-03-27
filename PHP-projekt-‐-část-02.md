### navigace do view souborů

```
        <nav class="navbar navbar-expand-lg navbar-dark bg-dark mb-4">
            <div class="container-fluid">
                <a class="navbar-brand" href="#">Knihovna</a>
                <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav"
                    aria-controls="navbarNav" aria-expanded="false" aria-label="Přepnout navigaci">
                    <span class="navbar-toggler-icon"></span>
                </button>
                <div class="collapse navbar-collapse" id="navbarNav">
                    <ul class="navbar-nav">
                        <li class="nav-item">
                            <a class="nav-link" href="../../views/books/book_create.php">Přidat knihu</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link" href="../../controllers/books_list.php">Výpis knih</a>
                        </li>
                    </ul>
                </div>
            </div>
        </nav>
```

### úprava `app\models\Book.php`
- Přidáme metodu `getAll()`, která pomocí PDO načítá všechny knihy z databáze a vrací je jako asociativní pole.

```

```

##### `return $stmt->fetchAll(PDO::FETCH_ASSOC);`
- `fetchAll(...)` „Získáme všechny řádky z výsledku SQL dotazu jako pole.“
- `PDO::FETCH_ASSOC` znamená: Každý řádek vrátíme jako asociativní pole – tj. klíče budou názvy sloupců.“

### úprava `app\controllers\BookController.php`
- Přidáme metodu `listBooks()`, která zavolá model `getAll()` a předá výsledek (`$books`) do `view/books_list.php`.
```

```

### nový soubor `app\controllers\books_list.php`
- Slouží jako vstupní bod pro výpis knih – vytvoří instanci controlleru `BookController` a **zavolá** jeho metodu `listBooks()`.
```

```

### nový soubor `app\views\books\books_list.php`
- Zobrazuje tabulku s výpisem knih předaných přes proměnnou `$books`, kterou dostane od **controlleru**.
```

```

##### Co dělá funkce `htmlspecialchars()`
- Funkce htmlspecialchars() v PHP převádí speciální znaky na jejich HTML entity, aby se zabránilo XSS (Cross-site scripting) útokům (např. vložení `<script>`) a výstup byl bezpečný pro zobrazení v HTML.

##### Co dělá funkce `number_format()`
- Funkce `number_format()` v PHP slouží k formátování čísel, např. pro zobrazení desetinných míst, oddělení tisíců a změnu desetinné čárky – tedy tak, aby číslo vypadalo hezky a srozumitelně pro lidi.