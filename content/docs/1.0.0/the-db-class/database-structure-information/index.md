---
title: "List Database Tables and Columns in PHP with the Db Class"
linkTitle: "Db - Database Structure Information"
url: /docs/1.0.0/db-database-structure-information/ # pinned: the permalinks are built from the title
date: 2024-03-29T09:02:14+01:00
draft: false
description: "Get the tables of a database and the names, types, keys and default values of their columns in PHP, with getTables(), getColumns() and getColumnsNames()."
noindex: false
comments: false
nav_weight: 700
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

This page provides a comprehensive guide on how to use the `Db` class to retrieve information about the database structure. It includes practical code samples for each method.

These methods are useful to build admin panels, code generators, export tools or installers, which have to work with tables they do not know in advance. The SQL query is adapted to the driver in use, so your code does not depend on `SHOW TABLES` or `information_schema`.

<!--more-->

- [Db::getTables](/docs/{{< param "doc_version">}}/db-database-structure-information/#dbgettables)
- [Db::getColumns](/docs/{{< param "doc_version">}}/db-database-structure-information/#dbgetcolumns)
- [Db::getColumnsNames](/docs/{{< param "doc_version">}}/db-database-structure-information/#dbgetcolumnsnames)

## Loading the Db class

To use the `Db` class, you first need to load it within the Dependency Injection (DI) container.

```php
use Migliori\PowerLitePdo\Db;

$container = require_once __DIR__ . '/../src/bootstrap.php';
$db = $container->get(Db::class);
```

{{< separator >}}

<article>

## Db::getTables() {.mt-5}

This method returns an array of table names from the database if successful, otherwise it returns false.

### Method Signature ### {#getTablesMethodSignature .mt-5}

```php
public function getTables(?string $debug = null): mixed
```

### Arguments Summary ### {#getTablesArgumentsSummary .mt-5}

| Argument | Type | Description | Example |
| --- | --- | --- | --- |
| $debug | {{< arguments/debug type="true" >}} | {{< arguments/debug description="true" >}} | {{< arguments/debug examples="true" >}} |

### Examples ### {#getTablesExamples .mt-5}

```php
$tables = $db->getTables();
if ($tables !== false) {
    foreach ($tables as $table) {
        echo "Table: $table\n";
    }
} else {
    echo "Failed to retrieve tables.\n";
}
```

</article>

{{< separator >}}

<article>

## Db::getColumns() {.mt-5}

This method retrieves information about the columns in a given table.

### Method Signature ### {#getColumnsMethodSignature .mt-5}

```php
public function getColumns(string $table, int $fetchParameters = PDO::FETCH_OBJ, $debug = false): mixed
```

### Arguments Summary ### {#getColumnsArgumentsSummary .mt-5}

| Argument | Type | Description | Example |
| --- | --- | --- | --- |
| $table | string | The name of the table | <pre class="{{< param "arguments_code_class">}}">users<br>orders<br>products</pre> |
| $fetchParameters | ?int | The fetch style. Defaults to `PDO::FETCH_OBJ` | <pre class="{{< param "arguments_code_class">}}">PDO::FETCH_OBJ<br>PDO::FETCH_ASSOC</pre> |
| $debug | {{< arguments/debug type="true" >}} | {{< arguments/debug description="true" >}} | {{< arguments/debug examples="true" >}} |

### Examples ### {#getColumnsExamples .mt-5}

```php
$columns = $db->getColumns('users');
var_dump($columns);
```

This will output the detailed column information for the 'users' table. For instance:

```php
array (size=5)
  0 =>
    object(stdClass)[33]
      public 'Field' => string 'id' (length=2)
      public 'Type' => string 'int(11) unsigned' (length=16)
      public 'Null' => string 'NO' (length=2)
      public 'Key' => string 'PRI' (length=3)
      public 'Default' => null
      public 'Extra' => string 'auto_increment' (length=14)
  1 =>
    // ... etc
```

</article>

{{< separator >}}

<article>

## Db::getColumnsNames() {.mt-5}

This method returns the column names of the target table.

### Method Signature ### {#getColumnsNamesMethodSignature .mt-5}

```php
public function getColumnsNames(string $table, ?string $debug = null): mixed
```

### Arguments Summary ### {#getColumnsNamesArgumentsSummary .mt-5}

| Argument | Type | Description | Example |
| --- | --- | --- | --- |
| $table | string | The name of the table | <pre class="{{< param "arguments_code_class">}}">users<br>orders<br>products</pre> |
| $debug | {{< arguments/debug type="true" >}} | {{< arguments/debug description="true" >}} | {{< arguments/debug examples="true" >}} |

### Examples ### {#getColumnsNamesExamples .mt-5}

```php
$columnNames = $db->getColumnsNames('users');

var_dump($columnNames);
```

In this example, we are fetching the column names of the 'users' table.

</article>

{{< separator >}}

## Example: Display Any Table {.mt-5}

This example combines `getColumnsNames()` with [`Db::select()`](/docs/{{< param "doc_version" >}}/db-selecting-and-fetching-records/#select) to display a table without knowing its columns:

```php
$table = 'users';
$columns = $db->getColumnsNames($table);

if ($columns !== false) {
    echo implode(' | ', $columns) . "\n";

    $db->select($table, $columns);
    while ($row = $db->fetch(PDO::FETCH_ASSOC)) {
        echo implode(' | ', $row) . "\n";
    }
}
```

If the table name comes from the user, check first that it is in the array returned by `getTables()`: a table name [cannot be bound as a placeholder](/docs/{{< param "doc_version" >}}/security/#check-table-names-column-names-and-sort-orders).
