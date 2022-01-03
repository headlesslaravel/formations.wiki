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

Create a formation class using artisan:

```
php artisan make:formation ArticleFormation
```

And then [route the formation](https://github.com/headlesslaravel/formations/wiki/Routes)

```php
Route::formation('articles', ArticleFormation::class);
```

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