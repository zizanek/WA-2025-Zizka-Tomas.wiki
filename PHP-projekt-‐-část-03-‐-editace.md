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

### 1) soubor app\views\books\books_edit_delete.php

- V tomto souboru se zobrazí tabulka, kde navíc budou tlačítka pro editaci a mazání.
- Pokud stiskneme tlačítko "editovat" zobrazí se formulář, do kterého se načtou data **podle předávaného id**.
 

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

#### kód formuláře, do kterého se načtou data existujícího záznamu

```html
    <?php if ($editMode): ?>
        <div class="row justify-content-center mt-5">
            <div class="col-md-8">
                <div class="card">
                    <div class="card-header bg-primary text-white text-center">
                    <h2>Upravit knihu: <?= htmlspecialchars($bookToEdit['title']) ?></h2>
                    </div>
                    <div class="card-body">
                        <form action="../../controllers/book_update.php" method="post">
                            <input type="hidden" name="id" value="<?= $bookToEdit['id'] ?>">
                            <div class="mb-3">
                                <label class="form-label">ID knihy:</label>
                                <input type="text" class="form-control" value="<?= $bookToEdit['id'] ?>" disabled>
                            </div>
                            <div class="mb-3">
                                <label for="title" class="form-label">Název knihy:</label>
                                <input type="text" id="title" name="title" class="form-control" required value="<?= htmlspecialchars($bookToEdit['title']) ?>">
                            </div>

                            <div class="mb-3">
                                <label for="author" class="form-label">Autor:</label>
                                <input type="text" id="author" name="author" class="form-control" required value="<?= htmlspecialchars($bookToEdit['author']) ?>">
                            </div>

                            <div class="mb-3">
                                <label for="category" class="form-label">Kategorie:</label>
                                <input type="text" id="category" name="category" class="form-control" value="<?= htmlspecialchars($bookToEdit['category']) ?>">
                            </div>

                            <div class="mb-3">
                                <label for="subcategory" class="form-label">Podkategorie:</label>
                                <input type="text" id="subcategory" name="subcategory" class="form-control" value="<?= htmlspecialchars($bookToEdit['subcategory']) ?>">
                            </div>

                            <div class="mb-3">
                                <label for="year" class="form-label">Rok vydání:</label>
                                <input type="number" id="year" name="year" class="form-control" required value="<?= htmlspecialchars($bookToEdit['year']) ?>">
                            </div>

                            <div class="mb-3">
                                <label for="price" class="form-label">Cena:</label>
                                <input type="number" id="price" name="price" class="form-control" step="0.01" required value="<?= htmlspecialchars($bookToEdit['price']) ?>">
                            </div>

                            <div class="mb-3">
                                <label for="isbn" class="form-label">ISBN:</label>
                                <input type="text" id="isbn" name="isbn" class="form-control" required value="<?= htmlspecialchars($bookToEdit['isbn']) ?>">
                            </div>

                            <div class="mb-3">
                                <label for="description" class="form-label">Popis:</label>
                                <textarea id="description" name="description" class="form-control" rows="3"><?= htmlspecialchars($bookToEdit['description']) ?></textarea>
                            </div>

                            <div class="mb-3">
                                <label for="link" class="form-label">Odkaz:</label>
                                <input type="url" id="link" name="link" class="form-control" value="<?= htmlspecialchars($bookToEdit['link']) ?>">
                            </div>

                            <button type="submit" class="btn btn-success w-100">Uložit změny</button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    <?php endif; ?>

```

- Velmi důležitá je zde podmínka `<?php if ($editMode): ?>`, která zajišťuje logiku pro zobrazení formuláře (formulář chceme  zobrazit, jen když dá uživatel pokyn k editaci). Tato podmínka souvisí s kódem, který je potřeba umístit na začátek souboru `books_edit_delete.php`

```php
<?php
require_once '../../models/Database.php';
require_once '../../models/Book.php';

$db = (new Database())->getConnection();
$bookModel = new Book($db);
$books = $bookModel->getAll();

$editMode = false;
$bookToEdit = null;

if (isset($_GET['edit'])) {
    $editId = (int)$_GET['edit'];
    $bookToEdit = $bookModel->getById($editId);
    if ($bookToEdit) {
        $editMode = true;
    }
}
?>
```




### 2) soubor app\models\Book.php

- Do modelu je potřeba přidat metody, které budou zajišťovat potřebné DB operace.

#### metoda `getById`
```php
    public function getById($id) {
        $sql = "SELECT * FROM books WHERE id = :id";
        $stmt = $this->db->prepare($sql);
        $stmt->execute([':id' => $id]);
        return $stmt->fetch(PDO::FETCH_ASSOC);
    }
```

#### metoda `update`
```php
    public function update($id, $title, $author, $category, $subcategory, $year, $price, $isbn, $description, $link) {
        $sql = "UPDATE books 
                SET title = :title,
                    author = :author,
                    category = :category,
                    subcategory = :subcategory,
                    year = :year,
                    price = :price,
                    isbn = :isbn,
                    description = :description,
                    link = :link
                WHERE id = :id";
    
        $stmt = $this->db->prepare($sql);
        return $stmt->execute([
            ':id' => $id,
            ':title' => $title,
            ':author' => $author,
            ':category' => $category,
            ':subcategory' => $subcategory,
            ':year' => $year,
            ':price' => $price,
            ':isbn' => $isbn,
            ':description' => $description,
            ':link' => $link
        ]);
    }
```

#### metoda `delete`
```php
    public function delete($id) {
        $sql = "DELETE FROM books WHERE id = :id";
        $stmt = $this->db->prepare($sql);
        return $stmt->execute([':id' => $id]);
    }
```

### 3) soubor app\controllers\book_update.php

- Soubor `book_update.php` v adresáři `app/controllers` slouží k zpracování odeslaného formuláře pro úpravu knihy – přijme data pomocí metody `POST`, předá je modelu `Book`, kde se aktualizují údaje o konkrétní knize v databázi - metoda `update()`, a následně přesměruje uživatele zpět na stránku s výpisem knih, čímž dokončí proces editace.

```php
<?php
    require_once '../models/Database.php';
    require_once '../models/Book.php';

    if ($_SERVER["REQUEST_METHOD"] == "POST") {
        $id = (int)$_POST['id'];
        $title = htmlspecialchars($_POST['title']);
        $author = htmlspecialchars($_POST['author']);
        $category = htmlspecialchars($_POST['category']);
        $subcategory = !empty($_POST['subcategory']) ? htmlspecialchars($_POST['subcategory']) : null;
        $year = intval($_POST['year']);
        $price = floatval($_POST['price']);
        $isbn = htmlspecialchars($_POST['isbn']);
        $description = htmlspecialchars($_POST['description']);
        $link = htmlspecialchars($_POST['link']);

        $db = (new Database())->getConnection();
        $bookModel = new Book($db);

        $success = $bookModel->update(
            $id,
            $title,
            $author,
            $category,
            $subcategory,
            $year,
            $price,
            $isbn,
            $description,
            $link
        );

        if ($success) {
            header("Location: ../views/books/books_edit_delete.php");
            exit();
        } else {
            echo "Chyba při aktualizaci knihy.";
        }
    } else {
        echo "Neplatný požadavek.";
    }
```

### 4) soubor app\controllers\book_delete.php
- Soubor `book_delete.php` v adresáři `app/controllers`slouží **k odstranění knihy z databáze** – na základě předaného `id` přes `GET` zavolá metodu `delete()` v modelu `Book`, která **daný záznam smaže, a poté přesměruje uživatele zpět na stránku s výpisem knih**, čímž potvrdí úspěšné smazání. 

```
<?php
    require_once '../models/Database.php';
    require_once '../models/Book.php';

    if (isset($_GET['id'])) {
        $id = (int)$_GET['id'];

        $db = (new Database())->getConnection();
        $bookModel = new Book($db);

        if ($bookModel->delete($id)) {
            header("Location: ../views/books/books_edit_delete.php");
            exit();
        } else {
            echo "Chyba při mazání knihy.";
        }
    } else {
        echo "Neplatný požadavek.";
    }
```

### soubor 
- v tomto souboru... 

```

```

### Poznámky

#### Proč někdy používáme GET a jindy POST?

##### GET:
- **GET = dotaz na něco (často čtení nebo výběr dat)**
- Používá se, když něco chceme získat (GET data) – typicky ID z URL.
- **Data se posílají v URL (jsou viditelná)**. 
- Například:
  - `book_edit.php?id=5` - chceme načíst data knihy s **ID 5**
  - `book_delete.php?id=5` → chceme smazat knihu s **ID 5**
- Používáme tam, kde:
  - neprovádíme žádnou změnu, nebo
  - provádíme jednoduchou akci (např. smazání), u které nevadí, že je to viditelné v URL

##### POST:
- **POST = posíláme data (vytváření nebo úprava dat)**
- Používá se, když něco odesíláme nebo měníme. **Data se posílají skrytě v těle požadavku (nejsou vidět v URL).**
- Například: odeslání formuláře pro vytvoření nebo úpravu knihy.
- Používáme tam, kde:
  - měníme data v databázi;
  - chceme větší bezpečnost;
  - posíláme víc údajů (např. celý formulář).