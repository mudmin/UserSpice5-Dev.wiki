Viewing data is all well and good, but the power of a database comes when we can make changes to that data.

We've already connected our form to the database to read from the `foo` table. Now let's show how we can save the changes made in that form back into the database.

Here's a copy of the code found in `tutorial/form5.php`:

    <?php
    $foo_id = @$_GET['id'];
    $db = DB::getInstance();
    $fooData = $db->queryById('foo', $foo_id)->first();
    $myForm = new Form ([
        'name' => new FormField_Text,
        'save' => new FormField_ButtonSubmit,
    ], [
        'data' => $fooData,
        'dbtable' => 'foo', // tell the class the name of the database table to update
        'dbtableid' => $foo_id, // tell the class which record we are looking at
    ]);
    if (input::exists()) {
        $myForm->setNewValues($_POST); // load values from $_POST'd data
        $myForm->updateIfValid($foo_id); // update the database with $_POST'd data
    }
    echo $myForm->getHTML();

