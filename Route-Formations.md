Full resourceful controllers are available including soft delete endpoints.

```php
Route::formation('authors', AuthorFormation::class);
```
And even handles nested relationships:
```php
Route::formation('authors.articles', ArticleFormation::class);
```
3rd parameter is the methods / endpoints you would like to produce:
```php
Route::formation('authors.articles', ArticleFormation::class, ['index']);
```

The following will be guessed based on the model, or overide like so:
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