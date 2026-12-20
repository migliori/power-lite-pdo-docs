---
title: "Installation"
# linkTitle:
date: 2024-04-12T07:05:10+02:00
draft: false
noindex: false
comments: false
nav_weight: 15
nav_icon:
  vendor: fas
  name: download
  color: '#548289'
series:
  - Docs
categories:
#  -
tags:
#  -
images:
#  -
menu:
  main:
    weight: 200
    params:
      icon:
        vendor: fas
        name: download
---

The PowerLite PDO library is available on GitHub at [https://github.com/migliori/power-lite-pdo](https://github.com/migliori/power-lite-pdo) and is distributed under the [GNU General Public License v3.0](https://choosealicense.com/licenses/gpl-3.0/).

## Requirements

- PHP 8.0 or higher (since version 2.0.0; PHP 7.4 is supported up to version 1.4.1)
- The PDO extension, with the PDO driver of your database (e.g. `pdo_mysql`, `pdo_pgsql`)

Composer installs the other dependency, [PHP-DI](https://php-di.org/) 7, automatically.

## Install with Composer

To install the PowerLite PDO library, you need to use Composer, the PHP dependency manager. If you haven't installed Composer yet, you can download it from [here](https://getcomposer.org/).

Once you have Composer installed, you can install the PowerLite PDO library by running the following command in your terminal:

```sh
composer require migliori/power-lite-pdo
```

We recommend using Composer for installation as it handles dependencies and updates efficiently. However, if you prefer, you can also clone or download the library directly from Github.
