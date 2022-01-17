Importing models is very easy with formations

### Routing

```php
Route::formation(ArticleFormation::class)->import()
```

Which creates a `POST /imports/articles` endpoint 

And accepts a CSV upload via the `file` request parameter.

### Fields

Lastly, define the accepted fields within your formation:

```php
public function import(): array
{
    return [
        Field::make('title')->rules(['required', 'min:2']),
        Field::make('body')->rules(['required', 'min:2']),
        Field::make('author')->relation('name')->rules(['required', 'exists:users,name']),
    ];
}
```

### Errors Email

Any rows that fail will be skipped and emailed to you with the validation messages

This makes it very easy to re-upload only the failed rows after you correct the errors.