Although 25 lines is not unbearable (without the UserSpice classes it would probably take 4-10 times as many lines to get the same functionality) the `Forms` class can do even better. Here are several options you can set to tell the `Forms` class to make some assumptions and do some of the work automatically (most of these require that 'table' and 'tableId' are also set in the options):

* `'AutoLoad'=>true` - load the data from the database according to 'table' and 'tableId' settings (no more need to query the database and set `'data'=>$fooData` or use `$myData->setFieldValues($fooData)`)
* `'AutoLoadPosted'=>true` - load the data from `$_POST` which was posted from the form (no more need to call `$myData->setNewValues($_POST)` explicitly)
* `'AutoSave'=>true` - save the data automatically (no more need to call $myData->updateIfValid() or $myData->insertIfValid() explicitly)
* `'AutoShow'=>true`
* `'Autoload'=>true`
* `'default`=>'all'`

```php
<?php
$myForm = new Form([], [
    'dbtable' => 'foo',
    'default' => 'all',
]);
```