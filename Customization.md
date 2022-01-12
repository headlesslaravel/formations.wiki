If you want to control the request validation or endpoint responses...

you can override the following class definitions on a formation:


---


The form request for creating a resource
```php
public $create = CreateArticleRequest::class;
```
The form request for upadting a resource
```php
public $update = UpdateArticleRequest::class;
```
The api resource for resource responses
```php
public $resource = ArticleResource::class;
```

You can also override the controllers used:

```php
public $controller = \HeadlessLaravel\Formations\ResourceController::class;
```
```php
public $nested = \HeadlessLaravel\Formations\NestedController::class;
```

### Extending the controller

You can extend a controller and override a single method.

```php
<?php

namespace App\Http\Controllers;

use \HeadlessLaravel\Formations\ResourceController;

class ArticelController extends ResourceController
{
    public function store()
    {
        //
    }
}
```
Then add ArticleController as `$controller` in your ArticleFormation


### Formations in custom controllers

You can use a formation in a controller method. 

```php
<?php

class ArticleController
{
    public function index(ArticleFormation $articles)
    {
        $articles->validate();
        
        return view('articles.index', [
            'articles' => $articles->results()
        ]);
    }
}
```