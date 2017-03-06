The `Form` class has great power to speed up your coding significantly. However it has a bit of a learning curve. To facilitate learning how to use it, the UserSpice team has created this tutorial, documented in this wiki. Each page within the tutorial is documented with a sequential number, such as the following

* [[Tutorial: "Form" Class #0: Setup|Tutorial: "Form" Class #0: Setup]] (this page)
* [[Tutorial: "Form" Class #1: Introduction|Tutorial: "Form" Class #1: Introduction]] (the next page you will go to)
* [[Tutorial: "Form" Class #2: Validation|Tutorial: "Form" Class #2: Validation]] (the next page after that)
* ... and so on

The actual examples used in this tutorial are distributed with UserSpice in the `tutorial/` directory. However, to avoid having a performance hit on normal developmental or production sites, by default it is unavailable (commented out). If you edit `local/config.php` you will find these lines:

```php
        #'us_script_path' => array('local/', 'core/'),
        $forms_path = [/mywebapp/forms/',
                       US_ROOT_DIR.'local/forms/',
                       US_ROOT_DIR.'core/forms/',
                       # uncomment the line below to enable tutorial forms
                       #US_ROOT_DIR.'tutorial/forms/', 
        ];
        #'us_page_path' = US_ROOT_DIR,
```

Notice the 5th and 6th line of what is displayed above (3rd and 2nd from the end), each of which begin with a `#` sign. Change the 5th line so that this portion of your `local/config.php` now looks like this:

```php
        #'us_script_path' => array('local/', 'core/'),
        $forms_path = [/mywebapp/forms/',
                       US_ROOT_DIR.'local/forms/',
                       US_ROOT_DIR.'core/forms/',
                       # uncomment the line below to enable tutorial forms
                       US_ROOT_DIR.'tutorial/forms/', 
        ];
        #'us_page_path' = US_ROOT_DIR,
```

Note that the `#` sign has been removed. Now, assuming you have installed UserSpice in the users/ directory of your document root and assuming your domain name is www.example.com, you will be able to view the actual output of these tutorial scripts by navigating to www.example.com/users/tutorial/tutor1.php.  (Obviously you will need to alter your domain name and perhaps the directory as well, depending on where you installed UserSpice.)

Once you have the tutorial working on your web-site then you should move along in these wiki pages at the same time that you are moving along in the tutorial pages on your web-site. You can always edit/view the actual pages and forms in the tutorial directory to see the actual code which produces the output you are viewing in your browser. 

It is recommended that you don't make changes to those tutorial scripts in case you make a mistake and then have to re-install the scripts from scratch. But you can get around this by making a backup before you start.