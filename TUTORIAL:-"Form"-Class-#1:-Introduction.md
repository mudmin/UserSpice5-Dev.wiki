#Intended Audience
_This tutorial is designed for someone with an adequate grasp of HTML and PHP and SQL database usage. It would help if you understood already how to do basic CRUD (create/read/update/delete) forms in this type of environment. If you do not have this type of understanding already then this tutorial will probably not be of help to you._

#What the `Form` class is NOT
In HTML there is a special `<form...>...</form>` tag. That is only the smallest part of what we are talking about with regard to this class. For our context think of a form as all the page contents and code used to do CRUD (create, read, update, delete) on a database. Our class will help make that easy for you.

#Introduction to the `Form` class
A form can be thought of as a group of fields. To extend that definition, one form could contain multiple groups of fields in a nested fashion.  The UserSpice class `Form` (and its child classes) implements this type of definition, allowing you to define your form once and automatically get HTML generation, field validation, simple database execution (i.e., saving the values entered in the form) all very simply and in a standard way.

But to do this you have to define the form properly.

To show you how to define a form we will start with a very simple form, containing just a "name" text field and a "save" button. You will find this code on your UserSpice-installed web-site under `tutorial/form1.php`:

    <?php
    $myForm = new Form ([
        'name' => new FormField_Text,
        'save' => new FormField_ButtonSubmit,
    ]);
    echo $myForm->getHTML();

Now this is an overly simplistic example (it contains no validation, it does nothing with the data, etc.) but it shows you how the most simple form can be defined. If you load that page (in your browser open up `www.example.com/tutorial/form1.php`) and you will see something like this:

![Screenshot tutorial/form1.php](http://i.imgur.com/SmINBlc.png)

As you can see, there are some simple defaults (guesses based on the name of the field) for the text field the button, but it is a valid form.

Go ahead - try it out on tutorial/form1.php.

Let's pretty it up a bit by defining some display values for the fields (this is `tutorial/form1b.php`):

    <?php
    $myForm = new Form ([
        'name' => new FormField_Text([
            'display' => 'Field Name:',
        ]),
        'save' => new FormField_ButtonSubmit([
            'display' => 'Save The Whales',
        ]),
    ]);
    echo $myForm->getHTML();

Now it looks like this:

![Tutorial/form1b.php screenshot](http://i.imgur.com/5dBaaOJ.png)

Go ahead and take a look at that on your own web-site using `tutorial/form1b.php`.

Now we've displayed a simple form. Let's view some data from the database.

Click on the link here to go to the next step in the tutorial:

[[TUTORIAL: "Form" Class #2: Viewing Data]]

