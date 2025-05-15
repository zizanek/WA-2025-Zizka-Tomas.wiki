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

### 3. Oprávnění upravovat a mazat

Nyní musíme zajistit, aby se tlačítka `Upravit` a `Smazat` zobrazovala jen v řádcích kde `user_id` odpovídá přihlášenému uživateli.

Zároveň ale uživatel s oprávněním administrátora může upravovat a mazat všechny knihy. 

#### Úprava bloku `<td>Akce</td>`

Tento blok kódu:
```html
<td>
  <a href="?edit=<?= $book['id'] ?>" class="btn btn-sm btn-primary">Upravit</a>
  <a href="../../controllers/book_delete.php?id=<?= $book['id'] ?>" class="btn btn-sm btn-danger" onclick="return confirm('Opravdu chcete smazat tuto knihu?');">Smazat</a>
</td>
```

Nahradíme tímto kódem:
```html
<td>
    <?php
        $currentUserId = $_SESSION['user_id'] ?? null;
        $isAdmin = ($_SESSION['role'] ?? '') === 'admin';
        $ownsBook = $currentUserId == $book['user_id'];

        if ($isAdmin || $ownsBook):
    ?>
        <a href="?edit=<?= $book['id'] ?>" class="btn btn-sm btn-primary">Upravit</a>
        <a href="../../controllers/book_delete.php?id=<?= $book['id'] ?>" class="btn btn-sm btn-danger" onclick="return confirm('Opravdu chcete smazat tuto knihu?');">Smazat</a>
    <?php else: ?>
        <span class="text-muted">Bez oprávnění</span>
    <?php endif; ?>
</td>
```

