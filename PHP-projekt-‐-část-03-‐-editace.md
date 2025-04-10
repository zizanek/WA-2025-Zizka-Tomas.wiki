## Editace záznamu v DB na frontendu

**Update (editace) záznamu** je z CRUD operací nejnáročnější implementovat.  

### Proč?

Na rozdíl od jednoduchého přidání nebo výpisu dat musíme při editaci řešit několik klíčových kroků:

1. **Načtení dat do formuláře**  
   Před samotnou editací potřebujeme získat stávající data z databáze a předvyplnit jimi formulář. Uživatel tak může upravit jen některé hodnoty, zatímco ostatní zůstanou nezměněné.

2. **Identifikace konkrétního záznamu**  
   Každý záznam v databázi musí mít unikátní identifikátor (typicky `id`), podle kterého poznáme, který záznam chceme upravit. Tento identifikátor musí být bezpečně přenesen z výpisu záznamů do editačního formuláře (např. pomocí URL parametru nebo skrytého inputu v HTML).

3. **Validace dat**  
   Před odesláním změn zpět do databáze je třeba nová data validovat – zkontrolovat, zda jsou v očekávaném formátu, zda nejsou prázdná, a případně zda nedojde k duplicitě.

4. **Zpracování formuláře a aktualizace v databázi**  
   Po odeslání formuláře se data zpracují v PHP skriptu, který provede SQL dotaz `UPDATE`. Je nutné dát pozor, aby byl dotaz bezpečný (ideálně s využitím **prepared statements** pro ochranu proti SQL injection).

5. **Zpětná vazba pro uživatele**  
   Po úspěšné aktualizaci je vhodné uživatele informovat, že změna proběhla v pořádku, případně zobrazit chybu v případě neúspěchu.

---

## Postup, jak implementovat editaci

### soubor app\views\books\books_edit_delete.php

- v tomto souboru se zobrazí tabulka, kde navíc budou tlačítka pro editaci a mazání
- pokud stiskneme tlačítko "editovat" zobrazí se formulář, do kterého se načtou data **podle předávaného id**
 

#### kód tabulky pro výpis knih a akčních tlačítek 
```html
    <h2>Výpis knih</h2>
    <?php if (!empty($books)): ?>
        <table class="table table-bordered table-hover">
            <thead class="table-primary">
                <tr>
                    <th>ID</th>
                    <th>Název</th>
                    <th>Autor</th>
                    <th>Kategorie</th>
                    <th>Rok</th>
                    <th>Cena</th>
                    <th>ISBN</th>
                    <th>Akce</th>
                </tr>
            </thead>
            <tbody>
            <?php foreach ($books as $book): ?>
                <tr>
                    <td><?= htmlspecialchars($book['id']) ?></td>
                    <td><?= htmlspecialchars($book['title']) ?></td>
                    <td><?= htmlspecialchars($book['author']) ?></td>
                    <td><?= htmlspecialchars($book['category']) ?></td>
                    <td><?= htmlspecialchars($book['year']) ?></td>
                    <td><?= number_format($book['price'], 2, ',', ' ') ?> Kč</td>
                    <td><?= htmlspecialchars($book['isbn']) ?></td>
                    <td>
                        <a href="?edit=<?= $book['id'] ?>" class="btn btn-sm btn-warning">Upravit</a>
                        <a href="../../controllers/book_delete.php?id=<?= $book['id'] ?>" class="btn btn-sm btn-danger" onclick="return confirm('Opravdu chcete smazat tuto knihu?');">Smazat</a>
                    </td>
                </tr>
            <?php endforeach; ?>
            </tbody>
        </table>
    
        <?php else: ?>
        <div class="alert alert-info">Žádná kniha nebyla nalezena.</div>
    <?php endif; ?>
```

- Z pohledu editace nebo mazání záznamů jsou důležité hlavně tyto řádky - díky nim jsme schopni předat `id` někam dál...

```html
<td>
    <a href="?edit=<?= $book['id'] ?>" class="btn btn-sm btn-warning">Upravit</a>
    <a href="../../controllers/book_delete.php?id=<?= $book['id'] ?>" class="btn btn-sm btn-danger" onclick="return confirm('Opravdu chcete smazat tuto knihu?');">Smazat</a>
</td>
```

### soubor 
- v tomto souboru... 

```

```

### soubor 
- v tomto souboru... 

```

```

### soubor 
- v tomto souboru... 

```

```

### soubor 
- v tomto souboru... 

```

```

