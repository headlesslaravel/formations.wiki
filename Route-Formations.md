
### Resource Routes

Full resourceful controllers are available including soft delete endpoints.

```php
Route::formation('authors', AuthorFormation::class);
```
| Method | Action | Endpoint | Name | Description |
| --------|--------|----------|-------|-------------|
| GET | index | /authors/ | authors.articles.index |
| GET | show | /authors/1 | authors.articles.show |
| GET | create | /authors/new | authors.articles.create | 
| POST | store | /authors/new | authors.articles.store | 
| GET | edit | /authors/1/edit | authors.articles.edit | 
| PUT | edit | /authors/1/edit | authors.articles.update | 
| DELETE | destroy | /authors/1/ | authors.articles.destory | 
| PUT | restore | /authors/1/restore | authors.articles.restore | 
| DELETE | force-delete | /authors/1/force-delete | authors.articles.force-delete |

### Nested Resource Routes

```php
Route::formation('authors.articles', ArticleFormation::class);
```
| Method | Action | Endpoint | Name | Description |
| --------|--------|----------|-------|-------------|
| GET | index | /authors/1/articles | authors.articles.index | List all articles of an author |
| GET | show | /authors/1/articles/1 | authors.articles.show | Show single article of an author |
| GET | create | /authors/1/articles/new | authors.articles.create | Show resources for creating an article |
| POST | store | /authors/1/articles/new | authors.articles.store | Handle the creating of a article |
| GET | edit | /authors/1/articles/1/edit | authors.articles.edit | Show resources for updating an article |
| PUT | edit | /authors/1/articles/1/edit | authors.articles.update | Handle the updating of a article |
| DELETE | destroy | /authors/1/articles/1/ | authors.articles.destory | Handle the destroying of a article |
| PUT | restore | /authors/1/articles/1/restore | authors.articles.restore | Handle the restoring of a article |
| DELETE | force-delete | /authors/1/articles/1/force-delete | authors.articles.force-delete | Handle the force deleting of a article |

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

### Limiting routes

The 3rd parameter is the methods / endpoints you would like to produce:
```php
Route::formation('authors.articles', ArticleFormation::class, ['index']);
```
Only `index` will be defined based on this option.