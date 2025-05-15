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