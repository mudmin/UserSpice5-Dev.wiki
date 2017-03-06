If you want to make our form more useful you will want to load the data from the database for the record identified in `$_GET['id']`.  

_You change this by editing the URL in the address bar of your browser - if you go to `www.example.com/tutorial/form3.php?id=2` then you would view the record with id=2; if you go to `www.example.com/tutorial/form3.php?id=27` then you would view the record with id=27 (but we only have 2 or 3 records in this tutorial database, so don't try id=27)._

We'll need to change our form a bit to match an actual table in your database (`foo` in our case). Here's what the database table structure for `foo` looks like:

![Database Structure for table `foo`](http://i.imgur.com/8gXWdXH.png)

So here is the form as it matches the structure in table `foo`:

    <?php
    $myForm = new Form ([
        'foo' => new FormField_Text,
        'a' => new FormField_Text,
        'b' => new FormField_Text,
        'bool' => new FormField_Checkbox,
        'save' => new FormField_ButtonSubmit,
    ]);
    echo $myForm->getHTML();



And to load the data from the database table we will make changes like this:

    <?php
    $foo_id = @$_GET['id'];
    $db = DB::getInstance();
    $fooData = $db->queryById('foo', $foo_id)->first();
    $myForm = new Form ([
        'foo' => new FormField_Text,
        'a' => new FormField_Text,
        'b' => new FormField_Text,
        'bool' => new FormField_Checkbox,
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

