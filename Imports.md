Importing models is very easy with formations

### Routing

```php
Route::formation(ArticleFormation::class)->resource('articles')->import()
```

| Method | Action | Endpoint | Name | Description |
| --------|--------|----------|-------|-----------|
| GET | create | /imports/{resource}| posts.imports.create | Download a import template file of headers |
| POST | store | /imports/{resource} | posts.imports.store | Accepts `file`, an upload of what to import  |


### Fields

Lastly, define the accepted fields within your formation:

```php
public function import(): array
{
    return [
        Field::make('title')->rules(['required', 'min:2']),
        Field::make('body')->rules(['required', 'min:2']),
        Field::make('author.name')->rules(['required', 'exists:users,name']),
        Field::make('category_title', 'category.title')->rules(['required', 'categories,title']),
    ];
}
```

### Errors Email

Any rows that fail will be skipped and emailed to you with the validation messages

This makes it very easy to re-upload only the failed rows after you correct the errors.