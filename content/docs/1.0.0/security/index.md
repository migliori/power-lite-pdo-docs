---
title: "Secure Database Credentials and Prevent SQL Injection in PHP"
linkTitle: "Security"
url: /docs/1.0.0/security/ # pinned: the permalinks are built from the title
draft: false
description: "Keep your PDO credentials out of the vendor folder and the public root, load them from a .env file, and protect your PHP queries against SQL injection."
noindex: false
# comments: false
nav_weight: 800
nav_icon:
  vendor: fas
  name: shield-halved
  color: '#548289'
series:
  - Docs
categories:
#  -
tags:
#  -
images:
#  -
# menu:
#   main:
#     weight: 100
#     params:
#       icon:
#         vendor: fas
#         name: book
#         color: '#e24d0e'
---

Two things need protecting in an application that uses PowerLite PDO: the database credentials, and the SQL queries that receive user input. This page covers both.

<!--more-->

## Protecting the Database Credentials

By default, the credentials are the constants defined in `vendor/migliori/power-lite-pdo/src/connection.php`: `PDO_DRIVER`, `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`, `DB_PORT` and `DB_CHARSET`. See [Getting Started](/docs/{{< param "doc_version" >}}/getting-started/) for their meaning.

Editing this file is fine for a first test, but it lives in the `vendor` folder: Composer can overwrite it when the package is updated. The two methods below avoid this. They work because `connection.php` only defines the constants that your application has not already defined.

### Relocating the Connection File

Create your own connection file outside the public document root, so that the web server can never serve it:

```php
<?php
// /config/connection.php, outside the public document root
define('PDO_DRIVER', 'mysql');
define('DB_HOST', 'localhost');
define('DB_NAME', 'my_database');
define('DB_USER', 'my_user');
define('DB_PASS', 'my_password');
define('DB_PORT', '3306');
define('DB_CHARSET', 'utf8mb4');
```

Then load it **before** `bootstrap.php`:

```php
use Migliori\PowerLitePdo\Db;

require_once __DIR__ . '/../config/connection.php';

$container = require_once __DIR__ . '/../vendor/migliori/power-lite-pdo/src/bootstrap.php';
$db = $container->get(Db::class);
```

Define all the constants: any that is missing takes the default value from the package.

### Using dotenv

[phpdotenv](https://github.com/vlucas/phpdotenv) loads environment variables from a `.env` file into `$_ENV`. It keeps the secrets out of your source code, and lets each developer or server have its own settings.

```sh
composer require vlucas/phpdotenv
```

Create the `.env` file outside the public document root:

```ini
DB_HOST=localhost
DB_NAME=my_database
DB_USER=my_user
DB_PASS="my_password"
```

Then use the variables to define the constants, again before loading `bootstrap.php`:

```php
use Migliori\PowerLitePdo\Db;

require_once __DIR__ . '/../vendor/autoload.php';

$dotenv = Dotenv\Dotenv::createImmutable(__DIR__ . '/..');
$dotenv->load();
$dotenv->required(['DB_HOST', 'DB_NAME', 'DB_USER', 'DB_PASS']);

define('PDO_DRIVER', 'mysql');
define('DB_HOST', $_ENV['DB_HOST']);
define('DB_NAME', $_ENV['DB_NAME']);
define('DB_USER', $_ENV['DB_USER']);
define('DB_PASS', $_ENV['DB_PASS']);
define('DB_PORT', '3306');
define('DB_CHARSET', 'utf8mb4');

$container = require_once __DIR__ . '/../vendor/migliori/power-lite-pdo/src/bootstrap.php';
$db = $container->get(Db::class);
```

Add `.env` to your `.gitignore` so that it is never committed.

## Preventing SQL Injection

### Pass Values as Arrays or Placeholders

When the `$where` argument is an associative array, the values are sent to PDO as placeholders and are never inserted into the SQL string:

```php
// Safe: the value is bound by PDO
$db->select('users', ['id', 'name'], ['email' => $_POST['email']]);
```

With your own SQL, write the placeholders yourself. This applies to the Db class and to the Query Builder:

```php
// Safe: prepared query with the Db class
$db->query('SELECT id, name FROM users WHERE email = :email', ['email' => $_POST['email']]);

// Safe: prepared query with the Query Builder
$queryBuilder->query('SELECT id, name FROM users WHERE email = :email')
             ->placeholders(['email' => $_POST['email']])
             ->execute();
```

Never concatenate user input into a query:

```php
// Vulnerable: do not do this
$db->query("SELECT id, name FROM users WHERE email = '" . $_POST['email'] . "'");
```

See [SQL query execution with the Db class](/docs/{{< param "doc_version" >}}/db-sql-query-execution/) and [with the Query Builder](/docs/{{< param "doc_version" >}}/query-builder-sql-query-execution/) for more examples.

### Check Table Names, Column Names and Sort Orders

PDO placeholders only work for values. Table names, column names and `ORDER BY` clauses cannot be bound, so compare them with a list of allowed values when they come from the user:

```php
$allowed = ['name', 'email', 'created_at'];
$orderBy = in_array($_GET['sort'] ?? '', $allowed, true) ? $_GET['sort'] : 'name';

$db->select('users', ['id', 'name'], [], ['orderBy' => $orderBy]);
```

## Turning Debug Off in Production

The debug mode displays the SQL queries on the page. Use it during development only, or register the output with the `'silent'` mode instead of displaying it. See [Debugging](/docs/{{< param "doc_version" >}}/debugging-in-powerlitepdo/).
