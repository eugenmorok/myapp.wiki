Создание модели `User` — это отличный способ улучшить организацию кода и отделить логику работы с данными от контроллеров. Мы создадим модель `User`, которая будет отвечать за взаимодействие с таблицей `users` в базе данных. Для этого используем паттерн **Active Record** (или **Data Mapper**, если вы позже перейдете на ORM, например, Eloquent в Laravel).

---

### Шаг 1: Создание папки для моделей
Создайте папку `models` в вашем проекте. Структура проекта теперь будет выглядеть так:

```
myapp/
├── config/
│   └── database.php
├── controllers/
│   ├── HomeController.php
│   ├── AboutController.php
│   └── ContactController.php
├── models/
│   └── User.php
├── views/
│   ├── home.php
│   ├── about.php
│   └── contact.php
├── index.php
├── routes.php
└── bootstrap.php
```

---

### Шаг 2: Создание модели `User`
Создайте файл `User.php` в папке `models`. Этот класс будет отвечать за работу с таблицей `users`.

#### `models/User.php`:
```php
<?php
// models/User.php

class User {
    // Подключение к базе данных
    private $pdo;

    public function __construct() {
        $this->pdo = db(); // Используем функцию db() из bootstrap.php
    }

    // Получить всех пользователей
    public function all() {
        $stmt = $this->pdo->query("SELECT * FROM users");
        return $stmt->fetchAll(PDO::FETCH_ASSOC);
    }

    // Получить пользователя по ID
    public function find($id) {
        $stmt = $this->pdo->prepare("SELECT * FROM users WHERE id = :id");
        $stmt->execute(['id' => $id]);
        return $stmt->fetch(PDO::FETCH_ASSOC);
    }

    // Создать нового пользователя
    public function create($name, $email) {
        $stmt = $this->pdo->prepare("INSERT INTO users (name, email) VALUES (:name, :email)");
        $stmt->execute(['name' => $name, 'email' => $email]);
        return $this->pdo->lastInsertId();
    }

    // Обновить пользователя
    public function update($id, $name, $email) {
        $stmt = $this->pdo->prepare("UPDATE users SET name = :name, email = :email WHERE id = :id");
        $stmt->execute(['id' => $id, 'name' => $name, 'email' => $email]);
        return $stmt->rowCount();
    }

    // Удалить пользователя
    public function delete($id) {
        $stmt = $this->pdo->prepare("DELETE FROM users WHERE id = :id");
        $stmt->execute(['id' => $id]);
        return $stmt->rowCount();
    }
}
```

---

### Шаг 3: Обновление `bootstrap.php`
Добавьте автозагрузку моделей в `bootstrap.php`.

#### `bootstrap.php`:
```php
<?php
// bootstrap.php

// Автозагрузка классов
spl_autoload_register(function ($class) {
    if (file_exists("controllers/{$class}.php")) {
        require "controllers/{$class}.php";
    } elseif (file_exists("models/{$class}.php")) {
        require "models/{$class}.php";
    }
});

// Функция для рендеринга представлений
function view($view, $data = []) {
    extract($data);
    require "views/{$view}.php";
}

// Подключение к базе данных
function db() {
    static $pdo = null;

    if ($pdo === null) {
        $config = require 'config/database.php';

        try {
            $pdo = new PDO(
                "mysql:host={$config['host']};dbname={$config['dbname']};charset={$config['charset']}",
                $config['username'],
                $config['password']
            );
            $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
        } catch (PDOException $e) {
            die("Ошибка подключения к базе данных: " . $e->getMessage());
        }
    }

    return $pdo;
}
```

---

### Шаг 4: Использование модели в контроллере
Теперь обновите `HomeController.php`, чтобы он использовал модель `User` для получения данных.

#### `controllers/HomeController.php`:
```php
<?php
// controllers/HomeController.php

class HomeController {
    public function index() {
        // Создаем экземпляр модели User
        $userModel = new User();

        // Получаем всех пользователей
        $users = $userModel->all();

        // Передаем данные в представление
        view('home', ['title' => 'Главная страница', 'users' => $users]);
    }
}
```

---

### Шаг 5: Обновление представления `home.php`
Представление `home.php` остается без изменений, так как оно уже использует переменную `$users`.

#### `views/home.php`:
```php
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title><?= $title ?></title>
</head>
<body>
    <h1>Добро пожаловать на главную страницу!</h1>
    <nav>
        <a href="/">Главная</a> |
        <a href="/about">О нас</a> |
        <a href="/contact">Контакты</a>
    </nav>

    <h2>Список пользователей</h2>
    <ul>
        <?php foreach ($users as $user): ?>
            <li>
                <?= htmlspecialchars($user['name']) ?> 
                (<?= htmlspecialchars($user['email']) ?>)
            </li>
        <?php endforeach; ?>
    </ul>
</body>
</html>
```

---

### Шаг 6: Проверка работы
1. Убедитесь, что Apache и MySQL запущены в XAMPP.
2. Откройте браузер и перейдите по адресу `http://localhost/myapp/`.
3. Если всё настроено правильно, вы увидите главную страницу со списком пользователей из базы данных.

---

### Шаг 7: Дополнительные улучшения
1. **Валидация данных**: Добавьте проверку данных перед сохранением в базу.
2. **Исключения**: Обрабатывайте исключения при работе с базой данных.
3. **ORM**: В будущем можно перейти на использование ORM, например, Eloquent (если проект будет расти).

---

### Итог
Теперь ваш проект использует модель `User` для работы с таблицей `users`. Это улучшает организацию кода и делает его более поддерживаемым. Если возникнут вопросы, пишите! 😊