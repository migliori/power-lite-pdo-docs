---
title: "Db Class: Select Records, Rows, Values and Counts"
linkTitle: "Db - Selecting and Fetching Records"
url: /docs/1.0.0/db-selecting-and-fetching-records/ # pinned: the permalinks are built from the title
date: 2024-03-28T11:59:00+01:00
draft: false
description: "Run SELECT queries in a single PHP call with the Db class: select(), selectRow(), selectValue(), selectCount(), numRows() and getMaximumValue()."
noindex: false
comments: false
nav_weight: 200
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

This page provides a practical guide on how to use the `Db` class for selecting and fetching records from a database. The following methods of the `Db` class are covered:

- [Db::select](/docs/{{< param "doc_version">}}/db-selecting-and-fetching-records/#select)
- [Db::selectRow](/docs/{{< param "doc_version">}}/db-selecting-and-fetching-records/#selectrow)
- [Db::selectValue](/docs/{{< param "doc_version">}}/db-selecting-and-fetching-records/#selectvalue)
- [Db::selectCount](/docs/{{< param "doc_version">}}/db-selecting-and-fetching-records/#selectcount)
- [Db::numRows](/docs/{{< param "doc_version">}}/db-selecting-and-fetching-records/#numrows)
- [Db::getMaximumValue](/docs/{{< param "doc_version">}}/db-selecting-and-fetching-records/#getmaximumvalue)

Each method takes the whole query as arguments and runs it in one call. If you prefer to build the query step by step with chained methods, see [Selecting and Fetching Records with the Query Builder](/docs/{{< param "doc_version" >}}/query-builder-selecting-and-fetching-records/). To split the results into pages, use the [Pagination class](/docs/{{< param "doc_version" >}}/the-pagination-class/), which takes the same arguments.

<!--more-->

## Loading the Db class

To use the `Db` class, you first need to load it within the Dependency Injection (DI) container.

```php
use Migliori\PowerLitePdo\Db;

$container = require_once __DIR__ . '/../src/bootstrap.php';
$db = $container->get(Db::class);
```

{{< separator >}}

<article>

## Select() {.mt-5}

The `Db::Select()` method prepares and executes the SQL SELECT statement in a single function call.

### Method Signature ### {#selectMethodSignature .mt-5}

```php
public function select(
    string $from,
    string|array $fields,
    ?array $where = [],
    ?array $parameters = [],
    bool|string $debug = false
): mixed
```

### Arguments Summary ### {#selectArgumentsSummary .mt-5}

| Argument Name | Argument Type | Description | Examples |
| --- | --- | --- | --- |
| $from | {{< arguments/from type="true" >}} | {{< arguments/from description="true" >}} | {{< arguments/from examples="true" >}} |
| $fields | {{< arguments/fields type="true" >}} | {{< arguments/fields description="true" >}} | {{< arguments/fields examples="true" >}} |
| $where | {{< arguments/where type="true" >}} | {{< arguments/where description="true" >}} | {{< arguments/where examples="true" >}} |
| $parameters | {{< arguments/parameters type="true" >}} | {{< arguments/parameters description="true" >}} | {{< arguments/parameters examples="true" >}} |
| $debug | {{< arguments/debug type="true" >}} | {{< arguments/debug description="true" >}} | {{< arguments/debug examples="true" >}} |

### Examples ### {#selectExamples .mt-5}

{{< heading level="4" heading="Minimal example" small="Db::Select()" >}}

```php
$db->select('users', 'name');
while ($row = $db->fetch()) {
    echo $row->name;
}
```

{{< heading level="4" heading="Selecting multiple fields" class="mt-5" small="Db::Select()" >}}

```php
$db->select('users', ['id', 'name', 'email']);
while ($row = $db->fetch()) {
    echo $row->id . ', ' . $row->name . ', ' . $row->email;
}
```

{{< heading level="4" heading="Adding a WHERE clause" class="mt-5" small="Db::Select()" >}}

```php
$db->select('users', ['id', 'name', 'email'], ['status' => 'active']);
while ($row = $db->fetch()) {
    echo $row->id . ', ' . $row->name . ', ' . $row->email;
}
```

{{< heading level="4" heading="Adding a more complex WHERE clause" class="mt-5" small="Db::Select()" >}}

```php
$db->select('users', ['id', 'name', 'email'], ['users.id >' => 10, 'users.name LIKE' => '%me%']);
while ($row = $db->fetch()) {
    echo $row->id . ', ' . $row->name . ', ' . $row->email;
}
```

{{< heading level="4" heading="Adding parameters (selectDistinct, orderBy, groupBy, limit)" class="mt-5" small="Db::Select()" >}}

```php
$db->select('users', ['id', 'name', 'email'], ['status' => 'active'], ['limit' => 10, 'orderBy' => 'name ASC']);
while ($row = $db->fetch()) {
    echo $row->id . ', ' . $row->name . ', ' . $row->email;
}
```

{{< heading level="4" heading="Using a JOIN in the $from argument" class="mt-5" small="Db::Select()" >}}

```php
$db->select('users INNER JOIN profiles ON users.id = profiles.user_id', ['users.id', 'users.name', 'users.email', 'profiles.name AS profilesName'], ['status' => 'active']);
while ($row = $db->fetch()) {
    echo $row->id . ', ' . $row->name . ', ' . $row->email . ', ' . $row->profilesName;
}
```

{{< heading level="4" heading="Using the fetchAll method" class="mt-5" small="Db::Select()" >}}

```php
$db->select('users', ['id', 'name', 'email'], ['status' => 'active']);
$rows = $db->fetchAll();
foreach ($rows as $row) {
    echo $row->id . ', ' . $row->name . ', ' . $row->email;
}
```

</article>

{{< separator >}}

<article>

## selectRow()

The `Db::SelectRow()` method combines the preparation and execution of the SQL SELECT statement into a single function call. It returns an object or array containing the fetched record based on the specified `$fetchParameters`.

### Method Signature ### {#selectRowMethodSignature .mt-5}

```php
public function selectRow(
    string $from,
    mixed $fields = '*',
    mixed $where = [],
    int $fetchParameters = PDO::FETCH_OBJ,
    bool|string $debug = false
): mixed
```

### Arguments Summary ### {#selectRowArgumentsSummary .mt-5}

| Argument Name | Argument Type | Description | Examples |
| --- | --- | --- | --- |
| $from | {{< arguments/from type="true" >}} | {{< arguments/from description="true" >}} | {{< arguments/from examples="true" >}} |
| $fields | {{< arguments/fields type="true" >}} | {{< arguments/fields description="true" >}} | {{< arguments/fields examples="true" >}} |
| $where | {{< arguments/where type="true" >}} | {{< arguments/where description="true" >}} | {{< arguments/where examples="true" >}} |
| $fetchParameters | ?int | The PDO Fetch mode | PDO::FETCH_OBJ OR PDO::FETCH_ASSOC |
| $debug | {{< arguments/debug type="true" >}} | {{< arguments/debug description="true" >}} | {{< arguments/debug examples="true" >}} |

### Examples ### {#selectRowExamples .mt-5}

{{< heading level="4" heading="Simple Use Case" small="Db::selectRow()" >}}

```php
$result = $db->selectRow('users', '*', ['id' => 1]);
echo $result->name;
```

In this example, we are selecting all fields from the 'users' table where the 'id' is 1. The result is fetched as an object.

{{< heading level="4" heading="Complex Use Case with Joins and Specific Fields" class="mt-5" small="Db::selectRow()" >}}

```php
$result = $db->selectRow('users INNER JOIN profiles ON users.id = profiles.user_id', ['users.id', 'users.name', 'profiles.name AS profilesName'], 'users.id = 1', PDO::FETCH_ASSOC);
echo $result['name'] . ' - ' . $result['profilesName'];
```

In this example, we are selecting specific fields from a join between the 'users' and 'profiles' tables where the 'id' in 'users' table is 1. The result is fetched as an associative array. The 'debug' mode is also enabled.

</article>

{{< separator >}}

<article>

## selectValue()

The `Db::SelectValue()` method prepares and executes the SQL SELECT statement in a single function call and returns a single value from the first column of the first row of the result set.

### Method Signature ### {#selectValueMethodSignature .mt-5}

```php
public function selectValue(
    string $from,
    string $field,
    ?array $where = [],
    bool|string $debug = false
): mixed
```

### Arguments Summary ### {#selectValueArgumentsSummary .mt-5}

| Argument Name | Argument Type | Description | Examples |
| --- | --- | --- | --- |
| $from | {{< arguments/from type="true" >}} | {{< arguments/from description="true" >}} | {{< arguments/from examples="true" >}} |
| $field | {{< arguments/fields type="true" >}} | {{< arguments/fields description="true" >}} | {{< arguments/fields examples="true" >}} |
| $where | {{< arguments/where type="true" >}} | {{< arguments/where description="true" >}} | {{< arguments/where examples="true" >}} |
| $debug | {{< arguments/debug type="true" >}} | {{< arguments/debug description="true" >}} | {{< arguments/debug examples="true" >}} |

### Examples ### {#selectValueExamples .mt-5}

{{< heading level="4" heading="Basic Example" small="Db::SelectValue()" >}}

```php
$from = 'users'; // The table name
$field = ['email']; // The columns you want to select
$where = ['status' => 'active']; // The conditions for the WHERE clause

$userEmail = $db->selectValue($from, $field, $where);
echo $userEmail; // Outputs the email of the first active user
```

In this example, we are selecting the 'email' field from the 'users' table where the 'status' is 'active'. The method returns the email of the first active user found in the database.

</article>

{{< separator >}}

<article>

## selectCount()

The `Db::SelectCount()` method prepares and executes the SQL SELECT COUNT statement in a single function call and returns the count of records that match the specified conditions.

### Method Signature ### {#selectCountMethodSignature .mt-5}

```php
public function selectCount(
    string $from,
    string|array $fields = ['*' => 'rowsCount'],
    mixed $where = [],
    ?array $parameters = [],
    bool|string $debug = false
): mixed
```

### Arguments Summary ### {#selectCountArgumentsSummary .mt-5}

| Argument Name | Argument Type | Description | Examples |
| --- | --- | --- | --- |
| $from | {{< arguments/from type="true" >}} | {{< arguments/from description="true" >}} | {{< arguments/from examples="true" >}} |
| $fields | {{< arguments/fields type="true" >}} | {{< arguments/fields description="true" >}} | {{< arguments/fields examples="true" >}} |
| $where | {{< arguments/where type="true" >}} | {{< arguments/where description="true" >}} | {{< arguments/where examples="true" >}} |
| $parameters | {{< arguments/parameters type="true" >}} | {{< arguments/parameters description="true" >}} | {{< arguments/parameters examples="true" >}} |
| $debug | {{< arguments/debug type="true" >}} | {{< arguments/debug description="true" >}} | {{< arguments/debug examples="true" >}} |

### Examples ### {#selectCountExamples .mt-5}

{{< heading level="4" heading="Basic Example" small="Db::SelectCount()" >}}

```php
$from = 'users'; // The table name
$fields = ['*' => 'rowsCount']; // The columns you want to select
$where = ['status' => 'active']; // The conditions for the WHERE clause

$total = $db->selectCount($from, $fields, $where);
echo $total; // Outputs the count of active users
```

In this example, we are counting the number of records in the 'users' table where the 'status' is 'active'. The method returns the total count of active users.

</article>

{{< separator >}}

<article>

## numRows()

The `Db::numRows()` method returns the number of rows affected by the last executed SQL statement.

The count is always returned as an `int`, whatever the driver (some drivers, such as oci, firebird or pdo_mysql before PHP 8.1, return numbers as strings), or `false` on failure.

### Method Signature ### {#numRowsMethodSignature .mt-5}

```php
public function numRows(): int|false
```

### Examples ### {#numRowsExamples .mt-5}

{{< heading level="4" heading="Basic Example" small="Db::numRows()" >}}

```php
$db->select('users', '*', ['status' => 'active']);
$rowCount = $db->numRows();

echo $rowCount; // Outputs the number of active users retrieved
```

In this example, after executing a SELECT statement to retrieve all active users from the 'users' table, we use the `numRows()` method to get the number of rows returned by the query.

</article>

{{< separator >}}

<article>

## getMaximumValue()

The `Db::getMaximumValue()` method returns the maximum value of a field in a table. It runs a `SELECT MAX()` query, so NULL values are ignored on every driver.

An integer value is always returned as an `int`, whatever the driver. Other values (dates, decimals, text, integers beyond `PHP_INT_MAX`) are returned as the driver gives them. The method returns `false` if no value is found (empty table, or NULL values only).

### Method Signature ### {#getMaximumValueMethodSignature .mt-5}

```php
public function getMaximumValue(string $table, string $field): mixed
```

### Arguments Summary ### {#getMaximumValueArgumentsSummary .mt-5}

| Argument Name | Argument Type | Description | Examples |
| --- | --- | --- | --- |
| $table | string | The name of the table. | `'users'` |
| $field | string | The name of the field. Qualified field names are accepted. | `'id'`, `'users.id'` |

### Examples ### {#getMaximumValueExamples .mt-5}

{{< heading level="4" heading="Basic Example" small="Db::getMaximumValue()" >}}

```php
$maxId = $db->getMaximumValue('users', 'id');

echo $maxId; // Outputs the highest id of the 'users' table, e.g. 356
```

In this example, we get the highest `id` of the 'users' table. The value is returned as an `int`, or `false` if the table is empty.

</article>
