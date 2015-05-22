###Dependency Injection
You can also access `Datatables` class via Laravel's Dependency Injection. See example below:

```php
<?php namespace App\Http\Controllers;

use App\Http\Requests;
use App\User;
use Datatables;

class DemoController extends Controller
{

    public function getBasic()
    {
        return view('datatables.demo');
    }

    public function getBasicData(Datatables $datatables)
    {
        $users = User::select([
                 'id', 'name', 'email', 'created_at', 'updated_at'
        ]);

        return $datatables->usingEloquent($users)->make(true);
    }

}
```