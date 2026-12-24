---
title: "PHP Pagination Class for PDO Queries"
linkTitle: "The Pagination Class"
url: /docs/1.0.0/the-pagination-class/ # pinned: the permalinks are built from the title
date: 2024-03-29T11:46:58+01:00
draft: false
description: "Paginate PDO query results in PHP: the Pagination class selects the records of the current page, counts the total and generates the navigation links."
noindex: false
comments: false
nav_weight: 600
nav_icon:
  vendor: fas
  name: list-ol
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

The `Pagination` class selects the records of the current page, counts the total number of records and generates the HTML navigation links. You write a single `select()` call, without any `LIMIT` clause or `COUNT` query.

<!--more-->

## Minimal Example

```php
use Migliori\PowerLitePdo\Pagination;

$container = require_once __DIR__ . '/../src/bootstrap.php';
$pagination = $container->get(Pagination::class);

// 20 records per page instead of the default 10
$pagination->setRecordsPerPage(20);
$pagination->select('users', ['id', 'name', 'email'], ['status' => 'active'], ['orderBy' => 'name']);

while ($record = $pagination->fetch()) {
    echo $record->id . ', ' . $record->name . ', ' . $record->email . '<br>';
}

echo $pagination->pagine('/users.php');
```

The arguments of `select()` are the same as those of [`Db::select()`](/docs/{{< param "doc_version" >}}/db-selecting-and-fetching-records/#select). The current page is read from the querystring (`/users.php?p=2`).

## Main Methods

| Method | Purpose |
| --- | --- |
| `select()` | Selects the records of the current page |
| `fetch()`, `fetchAll()` | Return the selected records |
| `pagine($url)` | Returns the HTML of the navigation links |
| `setRecordsPerPage()` | Sets the number of records per page |
| `setCurrentPage()` | Sets the current page instead of reading it from the querystring |
| `setOptions()` | Changes the markup, the CSS classes and the format of the links |
| `getTotalRecordsCount()`, `getNumberOfPages()` | Return the totals, to display "120 results on 6 pages" for example |

Start with the [step-by-step guide](/docs/{{< param "doc_version" >}}/pagination-select-and-paginate-results/), then adapt the links to your design and your URLs with the [pagination options](/docs/{{< param "doc_version" >}}/pagination-options/).
