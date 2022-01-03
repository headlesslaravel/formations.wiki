
### Resource Routes

Full resourceful controllers are available including soft delete endpoints.

```php
Route::formation('authors', AuthorFormation::class);
```
### Nested Resource Routes

```php
Route::formation('authors.articles', ArticleFormation::class);
```
| Method | Action | Endpoint | Name | Description |
| --------|--------|----------|-------|-------------|
| GET | index | /authors/1/articles | authors.articles.index | List all articles of an author |
| GET | show | /authors/1/articles/1 | authors.articles.show | Show single article of an author |

todo: create, store, edit, update, delete, force-delete, restore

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

3rd parameter is the methods / endpoints you would like to produce:
```php
Route::formation('authors.articles', ArticleFormation::class, ['index']);
```
Only `index` will be defined based on this option.