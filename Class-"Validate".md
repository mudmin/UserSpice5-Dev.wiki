`Validation` is the process of checking data against a standard. It is a mainstay of database forms and UserSpice provides a simple and yet powerful class to use in your forms.

The `Validate` class in UserSpice allows you to check data for the following:
* `min` - a minimum length (number of characters)
 * an integer should be specified
 * `'zipcode' => [... 'min'=>5, ...]` means that data such as 1234 will not be accepted but 12345 or 1234567 will be accepted
* `max` - a maximum length (number of characters)
 * an integer should be specified
 * `'zipcode' => [... 'max'=>10, ...]` means that data such as 12345-12345 will not be accepted (11 characters) but 12345-1234 (10 characters) or 12345 (5 characters) will be accepted
* `min_val` - a minimum value
 * Any value can be specified (numeric or alphabetic). If the data supplied by the user is lexically (or numerically) less than this value then it will not be accepted.
 * `'age' => [..., 'min_val'=>18, ...]` means that someone who is 15 years old will not be accepted
* `max_val` - a maximum value
 * Any value can be specified (numeric or alphabetic). If the data supplied by the user is lexically (or numerically) greater than this value then it will not be accepted.
 * `'age' => [..., 'max_val'=>40, ...]` means that someone who is 45 years old will not be accepted
* `is_numeric` - require that data be numeric
 * specify either `true` or `false` (normally `true` - otherwise why would you specify it?)
 * `'age' => [..., 'is_numeric'=>true, ...]` means that the user must enter "40" instead of "forty"
* `required` - indicates that some value must be supplied
 * specify either `true` or `false` (normally `true` - otherwise why would you specify it?)
 * `'fname' => [..., 'required'=>true, ...]` means that the user will be required to enter a value for first name. If they leave it blank it will produce an error.
* `valid_email` - indicates that the data must form a valid email address (no check is done that the email address exists - simply that the form of the email is valid so that it *could* be a valid email recipient)
 * `'email_address' => [..., 'valid_email'=>true, ...]` means that the user will be required to enter a value that is formatted appropriately to be used as an email address. If they enter "foo@bar" that is not valid, but if they enter "foo@bar.com" then that is valid. 
* `matches` - allows you to match against a different field (often used in confirming passwords to ensure that the 2 passwords are identical)
 * `'pass2' => [..., 'matches'=>'password', ...]` means that the value entered in the "pass2" field must match the value entered in the "password" field.
* `regex` - an advanced type of validation allowing regular expressions to be used
 * `'ssn' => [..., 'regex'=>'/^\d{3}-\d{2}-\d{4}$/', ...]` means that the value entered in the "ssn" field must look like '123-12-1234' (3 digits followed by a dash followed by 2 digits followed by a dash followed by 4 digits).
 * Regular expressions are very powerful but relatively complicated. It is beyond the scope of this document to explain them in greater detail. Readers are encouraged to make use of the man [[tutorials on regular expressions that exist online|https://www.google.com/search?q=tutorial+regex]].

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

# Rule list

Validation rules are specified during the initial construction of the object.

In our example above this looked like this:

    $myValid = new Validate([
        'zipcode' => ['required'=>true, 'min'=>5, 'max'=>10],
        'email' => ['valid_email'=>true],
        'phone' => ['required'=>true, 'regex'=>'/(\(?\d{3}\)?)? *\d{3}-?\d{4}/', 'regex_display'=>'(999)999-9999']
    ]);

The 2-dimensional array passed to the object constructor defines the rules that the data must then conform to. The top level array

    [
        'zipcode' => ...,
        'email' => ...,
        'phone' => ...
    ]

is a hash where the key to the hash is the name of the field ('zipcode', 'email', 'phone') for which the rules will apply. The value (right side) is another array describing the rules. 

You can create a validation object with any number of fields to be validated (if there are 0 rules then validation is always successful). 

Each field can have any number of rules; if any rule for any field fails to validate then the validation as a whole fails.

# Methods

### `Validate::check()`
`Validate::check()` takes a single argument (normally `$_POST`) containing an array of fields with the values you wish to check if they have valid data. It simply checks whether the data matches the rules provided and returns true or false appropriately. As a by-product it stores the errors which can then be displayed for the user so that they can correct their erroneous data.

### `Validate::describe()`
`Validate::describe()` takes no arguments and returns a human-readable message to describe what types of checks are done on this data. The output of this function works better when the rules list consists of rules for only a single field.

### `Validate::displayErrors()`
`Validate::displayErrors()` takes no arguments and simply displays the errors calculated during `Validate::check()`. It is pretty-formatted with some embedded HTML to make display simple and easy.

### `Validate::errors()`
`Validate::errors()` takes no arguments and returns an array containing the errors. You can use this instead of `Validate::displayErrors()` if you have a requirement to format the error display in a specific way.