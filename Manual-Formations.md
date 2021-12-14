Use a formation in a controller method. All results are [paginated](https://laravel.com/docs/eloquent-resources#pagination). Simply typehint in your controller and call `results` to execute. The URL controls the `results` depending on the filter settings below. `validate` insures the query string values are valid based on the filter's rules. 

```php
<?php

class ArticleController
{
    public function index(ArticleFormation $articles)
    {
        $articles->validate();
        
        return view('articles.index', [
            'articles' => $articles->results()
        ]);
    }
}
```