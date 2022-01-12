### Overview

Formations combine Laravel features to form functioning API endpoints.

The index endpoint comes with [search, sort & filters](https://github.com/headlesslaravel/formations/wiki/Filters)

Response modes include Inertia, Blade or JSON.

### Install

Add to a Laravel 8+ / PHP 8+ project using composer:
```
composer require headlesslaravel/formations
```
Publish assets (config etc)
```
php artisan vendor:publish --provider="HeadlessLaravel\Formations\FormationProvider"
```

### Usage

Lets create a formation class using artisan.

> The model will be guessed based on the formation name or pass an option `--model=App\\Models\\Article`:

```
php artisan make:formation ArticleFormation
```

And then route the formation to create the fully functioning resource: [view routes](https://github.com/headlesslaravel/formations/wiki/Routes)

```php
Route::formation('articles', ArticleFormation::class);
```
Here is the formation located in `App\Http\Formations` with example [search, sort & filters](https://github.com/headlesslaravel/formations/wiki/Filters)

```php
<?php

namespace App\Http\Formations;

use HeadlessLaravel\Formation\Filter;
use HeadlessLaravel\Formation\Formation;

class ArticleFormation extends Formation
{
    /**
     * The model class,
     *
     * @var string
     */
    public $model = \App\Models\Article::class;
    
    /**
     * The column to use for select options,
     *
     * @var string
     */
    public $display = 'title';
    
    /**
     * The searchable columns,
     *
     * @var array
     */
    public $search = ['title', 'comments.body'];

    /**
     * The sortable columns.
     *
     * @var array
     */
    public $sort = ['created_at', 'comments'];

    /**
     * Define the filters.
     *
     * @return array
     */
    public function filters():array
    {
        return [
            Filter::make('author')->related(),
            Filter::make('published_at')->dateRange(),
            Filter::make('comments')->countRange(),
        ];
    }
}
```