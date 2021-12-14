Here are some scenarios and recipies:

### Auth restricted

Redirects to route('login') if unauthenticated.

```php
Filter::make('like')->exists()->auth(),
```

### Using a different public key

A url key different from the relationship or column name
```php
Filter::make('status', 'status_id'),
Filter::make('author', 'activeAuthor'),
```
```
/articles?status=1
```

### Adding a multiple values

Allow the filter to accept many values for the same key
```php
Filter::make('status')->multiple(),
```
```
/articles?status[]=active&status[]=draft
```

### Adding filter rules
Appends the rules set by the filter types.
```php
Filter::make('status')->withRules('in:active,inactive'),
```

### Adding value conditions
Add conditions based on the parameter value.
```php
Filter::make('status')
    ->when('active', function($query) {
        return $query->where('status', 'active');
    }),
```

### Appending the query
Add to the query to apply additional conditions.
```php
Filter::make('published')
    ->withQuery(function($query) {
        $query->whereNotNull('published_at');
    }),
```

### Converting to cents
When the public value is in dollars and db is in cents
```php
Filter::make('price')->asCents(),
```
```
/products?price=100 // where('price', 10000)
```

### Adding hardcoded filters

Useful for defining routes with filters: `/active`

```php
public function active(ArticleFormation $formation)
{
    $formation->merge(['status' => 'active']);

    return $formation->results();
}
```

### Adding query conditionals

For hard coding conditions within controllers:

```php
public function index($author_id, ArticleFormation $formation)
{
    $formation->where('author_id', $author->id);

    return $formation->results();
}
```