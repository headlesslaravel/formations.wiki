If you want to control the request validation or endpoint responses...

you can override the following class definitions on a formation:

```php
public $create = CreateArticleRequest::class;

public $update = UpdateArticleRequest::class;

public $resource = ArticleResource::class;
```

You can also override the controllers used:

```php
public $controller = \Dillingham\Formations\ResourceController::class;

public $nested = \Dillingham\Formations\NestedController::class;
```

And or extend the controller and override a single method.