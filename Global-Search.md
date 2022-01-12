To add global search to your app, define a route with what formations should be searched.

```php
Route::seeker('search', [
    PostFormation::class,
    AuthorFormation::class
]);
```

This will use the following formation details to populate the response

- `$model` for what model to query
- `$display` for what model value to display in results
- `$detailRouteName` to make a result link (guessed by default based on formation)
- `$search` for what columns are searchable

```
/search?term=hi
```
```json
{
   "data":[
      {
         "data":[
            {
               "value":1,
               "display":"Hi post"
            }
         ],
         "meta":{
            "route":"posts.show",
            "group":"posts"
         }
      },
      {
         "data":[
            {
               "value":2,
               "display":"Hi author"
            }
         ],
         "meta":{
            "route":"authors.show",
            "group":"authors"
         }
      }
   ]
}
```