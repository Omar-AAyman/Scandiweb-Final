# Scandiweb Product List

A product list app built on a small MVC framework written from scratch in native PHP, without Laravel or any other framework.

## Features

- Own router, request / response objects, controller base class and mysqli database layer (`core/`)
- Product types (DVD, Book, Furniture) extend an abstract `Product` model, so each type validates and saves its own attribute (size, weight or dimensions) without `if/switch` on the type
- Add product form with type-specific fields switched by jQuery
- Mass delete of selected products with AJAX
- Styles written in SASS

## Project layout

```
core/         App, Router, Request, Response, Controller, Model, Database
models/       Abstracts/Product, DVD, Book, Furniture
controllers/  ProductController
views/        products-list, add-product, layouts
public/       compiled CSS, JS, SCSS sources
```

## Run locally

```bash
composer install
mysql -u root -p scandiweb < products.sql   # DB_HOSTNAME, DB_NAME, ... are read from .env in index.php
php -S localhost:8000
```

## Stack

PHP 8 (OOP, no framework) · MySQL · jQuery / AJAX · SASS
