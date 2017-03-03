A form can be thought of as a group of fields. To extend that definition, one form could contain multiple groups of fields in a nested fashion.  The UserSpice class `Form` (and its child classes) implements this type of definition, allowing you to define your form once and automatically get HTML generation, field validation, simple database execution (i.e., saving the values entered in the form) all very simply and in a standard way.

But to do this you have to define the form properly.

To show you how to define a form we will start with a very simple form, containing just a "name" text field and a "save" button. You will need to make sure you have followed a few simple instructions to [create a new non-UserSpice page](set up non-UserSpice pages) on your own system (instead of `myapp/mypage.php` you will call it `tutorial/tutor1.php`), but once you have created the `tutorial/tutor1.php` file put this code into it:

    <?php
    $myForm = new Form ([
        'name' => new FormField_Text,
        'save' => new FormField_ButtonSubmit,
    ]);
    echo $myForm->getHTML();

Now this is an overly simplistic example (it contains no validation, it does nothing with the data, etc.) but it shows you how the most simple form can be defined. If you load that page (in your browser open up `www.example.com/tutorial/tutor1.php`) and you will see something like this:

![Screenshot tutorial/tutor1.php](http://i.imgur.com/1sku7V3.png)

As you can see, there is no label for either the text field or the button, but it is a valid form.

Let's pretty it up a bit by defining some display values for the fields (this is `tutorial/tutor2.php`):

    <?php
    $myForm = new Form ([
        'name' => new FormField_Text([
            'display' => 'Name:',
        ]),
        'save' => new FormField_ButtonSubmit([
            'display' => 'Save',
        ]),
    ]);
    echo $myForm->getHTML();

Now it looks like this:

![Tutorial/tutor2.php screenshot](http://i.imgur.com/8tBRxW8.png)

If you want to make it more useful you might want to save the ID of the record in a hidden field and load the data from the database and do something with the entered data when the user presses save.  Here's a slightly more involved example:

    <?php
    $foo_id = $_GET['id'];
    $db = DB::getInstance();
    $fooData = $db->queryById('foo', $foo_id)->first();
    $myForm = new Form ([
        'id' => new FormField_Hidden,
        'name' => new FormField_Text,
        'save' => new FormField_ButtonSubmit,
    ], [
        'data' => $fooData,
    ]);
    if (input::exists()) {
        $myForm->UpdateIfValid(); // don't remember actual name...
    }
    echo $myForm->getHTML();

