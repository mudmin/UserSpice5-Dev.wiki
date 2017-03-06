Viewing data is all well and good, but the power of a database comes when we can make changes to that data. After all, the "C" and the "U" in "CRUD Forms" stands for "Create" and "Update".

# Updating data in a table

We've already connected our form to the database to read from the `foo` table. Now let's show how we can save the changes made in that form back into the database.

Here's a copy of the code found in `tutorial/form5.php`:

```php
<?php
$fooId = Input::get('id');
$db = DB::getInstance();
$fooData = $db->queryById('foo', $fooId)->first();
$myForm = new Form([
    'foo' => new FormField_Text,
    'a' => new FormField_Text,
    'b' => new FormField_Text,
    'bool' => new FormField_Checkbox,
    'save' => new FormField_ButtonSubmit,
], [
    'data' => $fooData,
    'dbtable' => 'foo',
]);
if (Input::exists() && Input::get('save')) {
    $myForm->setNewValues($_POST);
    $myForm->updateIfValid($fooId, $errors);
    $fooData = $db->queryById('foo', $fooId)->first();
    $myForm->setFieldValues($fooData); // reload changed values from database table
}
echo $myForm->getHTML();
```

Let's look at the changes, line by line, from `tutorial/form2b.php` to `tutorial/form3a.php` above:

```php
$fooId = Input::get('id');
```

This line replaces the line with `@$_GET['id']` with some new "magic" from the `Input.php` class. Functionally the 2 lines are very similar, but using the `Input::get()` does some special filtering of the data received which is important from a security perspective.

```php
if (Input::exists() && Input::get('save')) {
    $myForm->setNewValues($_POST);
    $myForm->updateIfValid($fooId, $errors);
    $fooData = $db->queryById('foo', $fooId)->first();
    $myForm->setFieldValues($fooData); // reload changed values from database table
}
```

Using the `Input` class again (this time using the `exists()` method) we check to see if there is something in the $_POST variable. Checking the `Input::get('save')` just makes sure that the input we are getting is coming from our save button.

If we have values submitted from the form then we use the `$myForm->setNewValues()` method to tell $myForm about these new values.  Then we use the `$myForm->updateIfValid()` method to actually update the database.

Now the database is updated, but the data for our form was loaded up above, before we saved the new values. Since the `Form` class doesn't know when you want these new values to "become live" you need to tell it. So now we look up the data in the database again (using `$fooData = $db->queryById('foo', $fooId)->first()`) and then load that data into the form again using `$myForm->setFieldValues()` so that the form displayed below will display the newly saved values.

# Inserting new records

However, it's not enough to just update existing data - we need to be able to add new data to our database table. Here's another form definition (you can see it in `tutorial/form3b.php`):

```php
<?php
if (($fooId = Input::get('id')) || $fooId === '0') {
    $db = DB::getInstance();
    if (!$fooData = $db->queryById('foo', $fooId)->first()) {
        Redirect::to("http://somewhere.else.com");
    }
} else {
    $fooData = [
        'foo' => 'default value for foo',
        'a' => 'default a',
        'b' => 29,
        'bool' => true,
    ];
}
$myForm = new Form([
    'foo' => new FormField_Text,
    'a' => new FormField_Text,
    'b' => new FormField_Text,
    'bool' => new FormField_Checkbox,
    'save' => new FormField_ButtonSubmit,
], [
    'data' => $fooData,
    'dbtable' => 'foo',
]);
if (Input::exists()) {
    $myForm->setNewValues($_POST);
    if ($fooId || $fooId === '0') {
        $myForm->updateIfValid($fooId, $errors);
    } else {
        $fooId = $myForm->insertIfValid($errors);
    }
    $fooData = $db->queryById('foo', $fooId)->first();
    $myForm->setFieldValues($fooData); // reload changed values from database table
}
echo $myForm->getHTML();
```

Now if there is no value for `?id=n` then a `save` will result in the current data in the form being saved as a new record. If a value is supplied for `?id=n` then that record will be loaded into the form fields and a save will be an update to the existing record.

__NOTE: This would be a good form to look over carefully and perhaps even keep a bookmark to look at it. It has all the needed processing for a normal, single-record form.__

Again, let's look at the changes that we did to make this work:

```php
if (($fooId = Input::get('id')) || $fooId === '0') {
    $db = DB::getInstance();
    if (!$fooData = $db->queryById('foo', $fooId)->first()) {
        Redirect::to("http://somewhere.else.com");
    }
} else {
    $fooData = [
        'foo' => 'default value for foo',
        'a' => 'default a',
        'b' => 29,
        'bool' => true,
    ];
}
```

As you can see, instead of just getting the `$fooId` value, we actually check if it is a valid value. (We have to make sure `$fooId !== '0'` since '0' is considered a false value by PHP but is actually a legitimate id in the database. _In general if you can avoid `id=0` conditions you will save yourself a lot of extra coding hassle._) 

Being a little more careful, if we cannot find the specified `?id=n` then we redirect somewhere else (normally this would be to the calling page, probably).

If `$fooId` is empty then we set `$fooData` to a set of reasonable default values for a new record.

Now, whether from an existing record or from our default array, $fooData contains data to fill our form.

The form itself has not changed, but our processing afterwards has some big changes:

```php
if (Input::exists()) {
    $myForm->setNewValues($_POST);
    if ($fooId || $fooId === '0') {
        $myForm->updateIfValid($fooId, $errors);
    } else {
        $fooId = $myForm->insertIfValid($errors);
    }
    $fooData = $db->queryById('foo', $fooId)->first();
    $myForm->setFieldValues($fooData); // reload changed values from database table
}
```

If there is a legitimate id value in `$fooId`then we do the same $myForm->updateIfValid()`.  But if there is an empty `$fooId` then we are creating a new record and so we use `$myForm->insertIfValid()` instead. Note that we save the return value of that method and put it in `$fooId` because `insertIfValid()` returns the `$db->lastId()` so you know what the ID was on the record that was inserted.

Now, whether we got it from `?id=n` (updating a record) or whether we got it from the return value of `insertIfValid()` we now have a legitimate `$fooId` and can look it up using `$db->queryById(...)->first()` and set the values.

Other than field validation this is actually a useful form at this point!  So let's go to the next page and check out how to do field validation using UserSpice classes:  
[[TUTORIAL: "Form" Class #4: Validating Data]]