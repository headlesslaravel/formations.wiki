Coming soon

Within `PostFormation`:

```php
public $model = \App\Models\Post::class;

public function includes()
{
    return [

        Includes::make('reaction_count', 'comments.reactions')->count(),
        Includes::make('comment_upvotes', 'comments')->sum('upvotes'),
        Includes::make('highest_vote', 'comments.rating')->max('score'),
        Includes::make('lowest_vote', 'comments.rating')->min('score'),
        Includes::make('average_rating', 'reviews')->avg('rating'),

        Includes::make('ratings', 'comments.rating')
            ->resource(RatingResource::class)
            ->can('viewAny', Rating::class)
            ->scope('active'),
    ];
}
```
```
/users?includes:ratings,reaction_count,comment_upvotes,highest_vote,lowest_vote,average_rating
```
```json
{
    "users": [
        {
            "name": "Brian",
            "highest_vote": "1988"
            "lowest_vote": "2021"
            "average_rating": "5"
            "reaction_count": "5000",
            "ratings": [
                 {
                        "author": "Jane",
                        "score": "5",
                  }
            ]
        }
    ]
}
```

dynamic scopes: passing parameters to a scope when using includes

```
/users?includes=accounts&account-status=active
```

```php
Includes::make('accounts', 'users.accounts')
    ->scope('status', Request::input('account-status'));
    ->rule('account-status', ['required', 'in:active,inactive,draft']); 
```
```php
public function scopeStatus($query, $status)
{
    $query->where('status', $status');
}
```

> if rules contains `nullable`, the request parameter is optional, if not or contains required, its required and will be trigger validation error when request has the include but does not contain the include's scope parameter


Optional parameter

```php
Includes::make('accounts', 'users.accounts')
    ->scope('status', Request::input('account-status'))
    ->rule('account-status', 'nullable|in:active,draft');
```
```php
public function scopeStatus($query, $status = null)
{
    if($status) {
        $query->where('status', $status');
    }
}
### 