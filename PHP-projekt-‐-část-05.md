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

## Úpravy související s přidáním atributu `user_id` do tabulky `books`

### 1. Úprava metody `create` v `app\models\Book.php`

```php
public function create($title, $author, $category, $subcategory, $year, $price, $isbn, $description, $link, $images, $user_id) {

    // Vkládáme i user_id, abychom měli vazbu na uživatele
    $sql = "INSERT INTO books (
                title, author, category, subcategory, year, price, isbn, description, link, images, user_id
            ) VALUES (
                :title, :author, :category, :subcategory, :year, :price, :isbn, :description, :link, :images, :user_id
            )";
    
    $stmt = $this->db->prepare($sql);
    
    return $stmt->execute([
        ':title' => $title,
        ':author' => $author,
        ':category' => $category,
        ':subcategory' => $subcategory ?: null,
        ':year' => $year,
        ':price' => $price,
        ':isbn' => $isbn,
        ':description' => $description,
        ':link' => $link,
        ':images' => json_encode($images),
        ':user_id' => $user_id
    ]);
}
```

### 2. Úprava souboru `book_create.php` (`app\views\books\book_create.php`)
Do souboru `app\views\books\book_create.php` přidáme úplně nahoru kontrolu session, abychom nepovolili přístup nepřihlášenému uživateli.

```php
<?php
session_start();

if (!isset($_SESSION['user_id'])) {
    header("Location: ../../controllers/book_list.php");
    exit();
}
?>
```

### 3. Úprava příslušného controlleru, který volá předchozí metodu (`app\controllers\BookController.php`)

Je nyní nutné, aby se do modelu předalo ID přihlášeného uživatele.

Úprava controlleru `BookController.php`bude váš dnešní implementační úkol... Dnes můžete využít AI...

Cílem je, aby se do tabulky knihy uložilo i ID přihlášeného uživatele...

```php
```


### 4. Odstranění Notice související se `session_start()`
Pokud se vám objeví nějaké podobné hlášení:

*Notice: session_start(): Ignoring session_start() because a session is already active in C:\xampp\htdocs\WA-2025-Zizka-Tomas\Web01-SkA\03-php-projekt\app\views\books\book_list.php on line 1*

lze vyřešit takto:


```php
if (session_status() === PHP_SESSION_NONE) {
    session_start();
}

```
