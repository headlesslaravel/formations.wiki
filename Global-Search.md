To add global search to your app, define a route with what formations should be searched.

This will use the following formation details to populate the response

- `$display` property on each formation for the results
- `$detailRouteName` to make a result link (guessed by default based on formation)
- `$search` for what columns are searchable

```php
Route::seeker('search', [
    PostFormation::class,
    AuthorFormation::class
]);
```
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