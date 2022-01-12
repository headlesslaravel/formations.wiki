
### Resource Routes

Full resourceful controllers are available including soft delete endpoints.

```php
Route::formation('authors', AuthorFormation::class);
```
| Method | Action | Endpoint | Name |
| --------|--------|----------|-------|
| GET | index | /authors/ | authors.index |
| GET | show | /authors/1 | authors.show |
| GET | create | /authors/new | authors.create | 
| POST | store | /authors/new | authors.store | 
| GET | edit | /authors/1/edit | authors.edit | 
| PUT | edit | /authors/1/edit | authors.update | 
| DELETE | destroy | /authors/1/ | authors.destory | 
| PUT | restore | /authors/1/restore | authors.restore | 
| DELETE | force-delete | /authors/1/force-delete | authors.force-delete |

### Nested Resource Routes

```php
Route::formation('authors.articles', ArticleFormation::class);
```
| Method | Action | Endpoint | Name |
| --------|--------|----------|-------|
| GET | index | /authors/1/articles | authors.articles.index |
| GET | show | /authors/1/articles/1 | authors.articles.show |
| GET | create | /authors/1/articles/new | authors.articles.create |
| POST | store | /authors/1/articles/new | authors.articles.store |
| GET | edit | /authors/1/articles/1/edit | authors.articles.edit |
| PUT | edit | /authors/1/articles/1/edit | authors.articles.update |
| DELETE | destroy | /authors/1/articles/1/ | authors.articles.destory |
| PUT | restore | /authors/1/articles/1/restore | authors.articles.restore |
| DELETE | force-delete | /authors/1/articles/1/force-delete | authors.articles.force-delete |

### Pivot Resource Routes

```php
Route::formation('authors.articles', ArticleFormation::class)->pivot();
```

| Method | Action | Endpoint | Name | Description |
| --------|--------|----------|-------|-------------|
| GET | index | /posts/1/tags | posts.tags.index | List all tags of a post |
| GET | show | /posts/1/tags/1 | posts.tags.show | Show single tag of a post |
| POST | sync | /posts/1/tags/sync | posts.tags.sync | Accepts `selected` array of tags to sync  |
| POST | toggle | /posts/1/tags/toggle | posts.tags.toggle | Accepts `selected` array of tags to toggle |
| POST | attach | /posts/1/tags/attach | posts.tags.attach | Accepts `selected` array of tags to attach |
| DELETE | detach | /posts/1/tags/toggle | posts.tags.detach | Accepts `selected` array of tags to detach |

### Specific Routes

To choose only specific routes, call `->only()` with the `action` name

Only `index` will be defined based on this example:

```php
Route::formation('authors.articles', ArticleFormation::class)->only('index');
```

To choose what routes not to include, call `->except()` with the `action` name
 
`index` will be the only route not included route based on this example:

```php
Route::formation('authors.articles', ArticleFormation::class)->except(['index']);
```