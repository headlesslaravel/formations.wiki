Importing models is very easy with formations:

```php
Route::formation(ArticleFormation::class)->import()
```

Which creates a `POST /imports/articles` endpoint 

And accepts a CSV upload via the `file` request parameter.

Lastly, define the accepted fields within your formation:

```php
public function import(): array
{
    return [
        Field::make('title')->rules(['required', 'min:2']),
        Field::make('body')->rules(['required', 'min:2']),
        Field::make('author')->relation('name')->rules(['required', 'exists:users,name']),
    ];
}  ];
    }
```