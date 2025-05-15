## Úpravy související s oprávněním uživatelů k editaci a mazání knih

### 1. Úprava souboru `app/views/books/books_edit_delete.php`

Zajistíme, aby bylo vidět `user_id` v zobrazované tabulce.

´tyto řádky kódu vložíme na správné místo.
```
<th>user ID</th>
```

```
<td><?= htmlspecialchars($book['user_id']) ?></td>
```

### 2. Musíme zajistit, aby v navigaci byla editace a mazání dostupná, jen pokud bude uživatel přihlášen

Tzn. navigační odkaz obalíme ve view souborech PHP podmínkou... 

```
<?php if (isset($_SESSION['username'])): ?>
    <li class="nav-item">
       <a class="nav-link" href="../views/books/books_edit_delete.php">Editace a mazání</a>
    </li>
<?php endif; ?>
```


musíme ale zajistit, také aby cesta nebyla vůbec dostupná pro nepřihlášeného uživatele...
Tzn. do souboru `app\views\books\books_edit_delete.php` přidáme na správné místo

```php
if (!isset($_SESSION['user_id'])) {
    header("Location: ../../controllers/book_list.php");
    exit();
}
```
