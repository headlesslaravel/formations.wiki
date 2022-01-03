If you want to control the request validation or endpoint responses...

you can override the following class definitions on a formation:

```php
public $create = CreateArticleRequest::class;

public $update = UpdateArticleRequest::class;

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