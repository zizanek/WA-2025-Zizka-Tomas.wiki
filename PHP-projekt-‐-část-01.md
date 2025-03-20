### Struktura projektu:

``` 
/03-php-projekt
│── /app
│   │── /controllers
│   │   │── BookController.php
│   │   │── CommentController.php
│   │   │── UserController.php
│   │
│   │── /models
│   │   │── Book.php
│   │   │── Comment.php
│   │   │── User.php
│   │   │── Database.php  (PDO připojení)
│   │
│   │── /views
│   │   │── /books
│   │   │   │── books_list.php     (Seznam knih)
│   │   │   │── book_details.php   (Detail knihy a komentáře)
│   │   │   │── book_create.php    (Přidání knihy)
│   │   │
│   │   │── /users
│   │   │   │── login.php          (Přihlášení)
│   │   │   │── register.php       (Registrace)
│
│── /public
│   │── /css
│   │   │── styles.css             (Vlastní CSS, pokud bude potřeba)
│   │── /js
│   │   │── scripts.js             (Případné JavaScriptové funkce)
│   │── /images
│   │── index.php                  (Hlavní router, směruje na kontrolery)
│
│── /config
│   │── config.php                 (Konfigurace připojení k DB)
│
│── /core
│   │── App.php                     (Jednoduchý router)
│   │── Controller.php               (Základní controller)
│   │── Model.php                    (Základní model)
│
│── .htaccess                        (Rewrite pravidla pro URL)
│── composer.json                     (Pokud bys chtěl později něco přidat přes Composer)
│── README.md                         (Popis projektu)
│── database.sql                       (Soubor s exportem struktury DB)

```
### Tabulka pro knihy

```sql
CREATE TABLE books (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    author VARCHAR(255) NOT NULL,
    category VARCHAR(100) DEFAULT NULL,
    subcategory VARCHAR(100) DEFAULT NULL,
    year INT NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    isbn VARCHAR(20) NOT NULL UNIQUE,
    description TEXT,
    link VARCHAR(255),
    images JSON DEFAULT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### soubor app\views\books\book_create.php
- v tomto souboru je formulář (musíme do něj přidat linky pro Bootstrap)

```html
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Přidat knihu</title>
    
    <!-- Bootstrap CSS -->
    
    
    <link rel="stylesheet" href="/public/css/styles.css">
</head>
<body class="bg-light">

    <div class="container mt-5">
        <div class="row justify-content-center">
            <div class="col-md-8">
                <div class="card">
                    <div class="card-header bg-primary text-white text-center">
                        <h2>Přidat novou knihu</h2>
                    </div>
                    <div class="card-body">
                        <form action="../../controllers/BookController.php" method="post" enctype="multipart/form-data">
                            
                            <div class="mb-3">
                                <label for="title" class="form-label">Název knihy: <span class="text-danger">*</span></label>
                                <input type="text" id="title" name="title" class="form-control" required>
                            </div>

                            <div class="mb-3">
                                <label for="author" class="form-label">Autor: <span class="text-danger">*</span></label>
                                <input type="text" id="author" name="author" class="form-control" required>
                            </div>

                            <div class="mb-3">
                                <label for="category" class="form-label">Kategorie:</label>
                                <input type="text" id="category" name="category" class="form-control">
                            </div>

                            <div class="mb-3">
                                <label for="subcategory" class="form-label">Podkategorie:</label>
                                <input type="text" id="subcategory" name="subcategory" class="form-control">
                            </div>

                            <div class="mb-3">
                                <label for="year" class="form-label">Rok vydání: <span class="text-danger">*</span></label>
                                <input type="number" id="year" name="year" class="form-control" required>
                            </div>

                            <div class="mb-3">
                                <label for="price" class="form-label">Cena: <span class="text-danger">*</span></label>
                                <input type="number" id="price" name="price" class="form-control" step="0.01" required>
                            </div>

                            <div class="mb-3">
                                <label for="isbn" class="form-label">ISBN: <span class="text-danger">*</span></label>
                                <input type="text" id="isbn" name="isbn" class="form-control" required>
                            </div>

                            <div class="mb-3">
                                <label for="description" class="form-label">Popis:</label>
                                <textarea id="description" name="description" class="form-control" rows="3"></textarea>
                            </div>

                            <div class="mb-3">
                                <label for="link" class="form-label">Odkaz:</label>
                                <input type="url" id="link" name="link" class="form-control">
                            </div>

                            <div class="mb-3">
                                <label for="images" class="form-label">Obrázky (můžete nahrát více):</label>
                                <input type="file" id="images" name="images[]" class="form-control" multiple accept="image/*">
                            </div>

                            <button type="submit" class="btn btn-success w-100">Uložit knihu</button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Bootstrap JS -->
    

</body>
</html>
```

### soubor app\models\Database.php
- v tomto souboru zajistíme připojení k databázi

```php
<?php

class Database {
    private $host = "localhost";
    private $db_name = "wa_2025_tz_01";
    private $username = "root";
    private $password = "";
    public $conn;

    public function getConnection() {
        
        // Odpojí připojení k databázi tím, že změní proměnnou $this->conn na null.
        // Ukončí existující PDO objekt, což může být užitečné pro správu paměti.
        $this->conn = null;
        
        try {
            
            // PDO (PHP Data Objects) – Bezpečné a univerzální připojení k databázi
            // PDO je rozhraní pro práci s databázemi v PHP.
            $this->conn = new PDO("mysql:host=" . $this->host . ";dbname=" . $this->db_name, $this->username, $this->password);
            
            $this->conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
            
            // Výpis informace o úspěšném připojení (pro testování)
            // echo "Připojení k databázi bylo úspěšné!<br>";
            
        } catch (PDOException $exception) {
            echo "Chyba připojení: " . $exception->getMessage();
        }
        return $this->conn;
    }
}

// Pro otestování připojení stačí tento soubor spustit
// Můžete tento kód zakomentovat po ověření
// $database = new Database();
// $database->getConnection();
```


### soubor app\models\Book.php
- model pro uložení dat (zatím)
- slouží jako model v MVC architektuře, který spravuje operace s databázovou tabulkou books (např. vkládání, aktualizaci, mazání a načítání knih).

```php
<?php

class Book {
    private $db;

    public function __construct($db) {
        $this->db = $db;
    }

    public function create($title, $author, $category, $subcategory, $year, $price, $isbn, $description, $link, $images) {
        
        // Dvojtečka označuje pojmenovaný parametr => Místo přímých hodnot se používají placeholdery.
        // PDO je pak nahradí skutečnými hodnotami při volání metody execute().
        // Chrání proti SQL injekci (bezpečnější než přímé vložení hodnot).
        $sql = "INSERT INTO books (title, author, category, subcategory, year, price, isbn, description, link, images) 
                VALUES (:title, :author, :category, :subcategory, :year, :price, :isbn, :description, :link, :images)";
        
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
            ':images' => json_encode($images) // Ukládání obrázků jako JSON
        ]);
    }
}
```

### soubor app\controllers\BookController.php
- provede uložení dat z formuláře do tabulky knihy
- obecně slouží jako controler v MVC architektuře, který zpracovává požadavky uživatele související s knihami, volá metody modelu Book.php a předává data do pohledů (views)

```php
<?php
require_once '../models/Database.php';
require_once '../models/Book.php';

class BookController {
    private $db;
    private $bookModel;

    public function __construct() {
        $database = new Database();
        $this->db = $database->getConnection();
        $this->bookModel = new Book($this->db);
    }

    public function createBook() {
        if ($_SERVER["REQUEST_METHOD"] == "POST") {
            $title = htmlspecialchars($_POST['title']);
            $author = htmlspecialchars($_POST['author']);
            $category = htmlspecialchars($_POST['category']);
            $subcategory = !empty($_POST['subcategory']) ? htmlspecialchars($_POST['subcategory']) : null;
            $year = intval($_POST['year']);
            $price = floatval($_POST['price']);
            $isbn = htmlspecialchars($_POST['isbn']);
            $description = htmlspecialchars($_POST['description']);
            $link = htmlspecialchars($_POST['link']);

            // Zpracování nahraných obrázků
            $imagePaths = [];
            if (!empty($_FILES['images']['name'][0])) {
                $uploadDir = '../public/images/';
                foreach ($_FILES['images']['tmp_name'] as $key => $tmp_name) {
                    $filename = basename($_FILES['images']['name'][$key]);
                    $targetPath = $uploadDir . $filename;

                    if (move_uploaded_file($tmp_name, $targetPath)) {
                        $imagePaths[] = '/public/images/' . $filename; // Relativní cesta
                    }
                }
            }

            // Uložení knihy do DB
            // if ($this->bookModel->create($title, $author, $category, $subcategory, $year, $price, $isbn, $description, $link, $imagePaths)) {
            //     header("Location: /public/books_list.php");
            //     exit();
            // } else {
            //     echo "Chyba při ukládání knihy.";
            // }

            // Uložení knihy do DB - dočasné řešení, než budeme mít výpis knih
            if ($this->bookModel->create($title, $author, $category, $subcategory, $year, $price, $isbn, $description, $link, $imagePaths)) {
                header("Location: /03-php-projekt/app/views/books/book_create.php");
                exit();
            } else {
                echo "Chyba při ukládání knihy.";
            }
        }
    }
}

// Volání metody při odeslání formuláře
$controller = new BookController();
$controller->createBook();
```



 