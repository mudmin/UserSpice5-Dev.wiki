`Validation` is the process of checking data against a standard. It is a mainstay of database forms and UserSpice provides a simple and yet powerful class to use in your forms.

The `Validate` class in UserSpice allows you to check data for the following:
* `min` - a minimum length (number of characters)
* `max` - a maximum length (number of characters)
* `min_val` - a minimum value
* `max_val` - a maximum value
* `is_numeric` - require that data be numeric
* `required` - indicates that some value must be supplied
* `valid_email` - indicates that the data must form a valid email address (no check is done that the email address exists - simply that the form of the email is valid so that it *could* be a valid email recipient)
* `matches` - allows you to match against a different field (often used in confirming passwords to ensure that the 2 passwords are identical)
* `regex` - an advanced type of validation allowing regular expressions to be used

A typical validation might look like this within an HTML form (as opposed to a form created with the UserSpice `Form` class):

    $myValid = new Validate([
        'zipcode' => ['required'=>true, 'min'=>5, 'max'=>10],
        'email' => ['valid_email'=>true],
        'phone' => ['required'=>true, 'regex'=>'/(\(?\d{3}\)?)? *\d{3}-?\d{4}/', 'regex_display'=>'(999)999-9999']
    ]);
    if ($myValid->check($_POST)) {
        // save the data
    }
    // ... other form processing
    <html>
    <body>
        <?= $myValid->displayErrors() ?>
        ... (rest of form) ...
    </body>
    </html>

{% highlight cpp linenos %}
class A {
  void func(double y) {
    return;
  }
}
{% endhighlight %}