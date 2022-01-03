If you want to control the request validation or endpoint responses...

you can override the following class definitions on a formation:

```php
// the form request for creating a resource

public $create = CreateArticleRequest::class;

// the form request for upadting a resource

public $update = UpdateArticleRequest::class;

// the api resource for resource responses

public $resource = ArticleResource::class;
```

You can also override the controllers used:

```php
public $controller = \HeadlessLaravel\Formations\ResourceController::class;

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