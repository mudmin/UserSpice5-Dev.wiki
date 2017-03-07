Class `Element` is the parent class of both `Form` and `FormField` (with all of their children). 

Options for `Form` (and children) are set using the 2nd argument of the constructor:

```php
$myForm = new Form([ ...not here... ], [ ...but here... ]);
```

while options for FormField_X classes are set using the 1st argument of the constructor:

```php
$myForm = new Form([
    'x' => new FormField_Text([ ...these are options for the FORMFIELD... ]),
], 
[ ...these are options for the FORM... ]);
```

Here are options of class `Element` which (therefore) can be set for any of the child classes as well:
* `elements` - All of these classes produce HTML code by combining various "elements", some of which may be repeating elements and some of which may be singleton elements. An advanced developer could examine the various classes and choose to change which elements were combined within a given class. The value passed should be an array. Very rarely should this option be used, if at all.
* `table` - set which database table a form or field is attached to
 * alias is `dbtable`
* `debug` - set a debug value (0=no debug output, 5=maximum verbosity)
* `KeepIf` - given a boolean value, keep this element if the boolean value is true or delete it if it is false
 * alias is `Keep_If`
* `DeleteIf` - given a boolean value, delete this element (whether field or form) if the boolean value is true, or keep it if the value is false
 * alias is `Delete_If`
* `DeleteIfEmpty` - On repeating element entities if the repeating element is empty (no data) then just delete the whole thing
 * alias is `Delete_If_Empty`
* `ExcludeElements` - similar to the function of the `elements` option, but instead of setting the whole array you just specify which elements you wish to exclude
 * alias is `Exclude_Elements`
* `errors` - pass a REFERENCE to a variable if you want to tie all `$errors` variables together
* `successes` - pass a REFERENCE to a variable if you want to tie all `$successes` variables together
* `NoData` - on repeating element entities if the repeating element is empty (no data) then replace that element with this string (normally an HTML-formatted message)
 * alias is `No_Data`

# Implementation Details
If you are going to do much development in-and-around Element/Form/FormField you will benefit from having at least a cursory understanding of how the class works.

At the top of the class `FormField` you see these definitions:

```php
        $HTML_Pre = '
            <div class="{DIV_CLASS}"> <!-- type={TYPE} id={FIELD_ID} name={FIELD_NAME} -->
              <label class="{LABEL_CLASS}" for="{FIELD_ID}">{LABEL_TEXT}
              <span class="{HINT_CLASS}" title="{HINT_TEXT}"></span></label>
              <br />',
        $HTML_Input = '
              <input class="{INPUT_CLASS}" type="{TYPE}" id="{FIELD_ID}" '
            .'name="{FIELD_NAME}" placeholder="{PLACEHOLDER}" value="{VALUE}" '
            .'{REQUIRED_ATTRIB} {EXTRA_ATTRIB} {DISABLED}>',
        $HTML_Post = '
            </div> <!-- {DIV_CLASS} (type={TYPE} id={FIELD_ID}, name={FIELD_NAME}) -->',
        ...
        $elementList = ['Pre', 'Input', 'Post'];
```

In brief (and over-simplifying), each of the items in `$elementList` will be prefixed with 'HTML_' and then the resulting variables will be concatenated together. You can see from the example above this will result in this HTML code:

```html
            <div class="{DIV_CLASS}"> <!-- type={TYPE} id={FIELD_ID} name={FIELD_NAME} -->
              <label class="{LABEL_CLASS}" for="{FIELD_ID}">{LABEL_TEXT}
              <span class="{HINT_CLASS}" title="{HINT_TEXT}"></span></label>
              <br />
              <input class="{INPUT_CLASS}" type="{TYPE}" id="{FIELD_ID}" name="{FIELD_NAME}" 
                    placeholder="{PLACEHOLDER}" value="{VALUE}" {REQUIRED_ATTRIB} {EXTRA_ATTRIB} {DISABLED}>',
            </div> <!-- {DIV_CLASS} (type={TYPE} id={FIELD_ID}, name={FIELD_NAME}) -->',
```

Now for each of those tokens enclosed in curly braces (`{DIV_CLASS}`, `{TYPE}`, `{FIELD_ID}`, etc.) we will look for a variable named $MACRO_X where X matches the token.  So we will find $MACRO_Div_Class, $MACRO_Type, and $MACRO_Field_Id in this case. For each of those we will do a simple search for the token (with the curly braces) and replace it with the contents of the corresponding variable.  

Here are a few MACRO definitions in that class:

```php
        $MACRO_Input_Class = 'form-control';
        ...
        $this->MACRO_Type = $this->getFieldType(); // getFieldType returns the contents of $this->_fieldType which contains 'text'
```

And if we are setting up a FormField with name 'X' then both $MACRO_FieldType and $MACRO_Name will return 'X'.

So if we look at just this line of HTML text (from the middle of what we put up above):

```html
        <input class="{INPUT_CLASS}" type="{TYPE}" id="{FIELD_ID}" name="{FIELD_NAME}" .../>
```

Then applying that search and replace we arrive at this code:

```html
        <input class="form-control" type="text" id="X" name="X" .../>
```

and that is what will be returned from `$myForm->getHTML()`

What this means is you can alter the operation of any of the classes by altering the contents of `$elementList`, by changing the contents of the relevant `$HTML_X` properties, or by changing the contents of the relevant `$MACRO_X` properties. Both HTML_X and MACRO_X values can be altered by use of the options.

So even though there is no 'input_class' nor 'post' option explicitly defined in any class you could change `$MACRO_Input_Class` and `$HTML_Post` as follows:

```php
    'x' => new FormField([
        'input_class' => 'myform-control',
        'post' => '</div> <!-- different html comment -->',
    ]),
```

# Repeating elements

One of the most important pieces remaining is that of repeating elements.  In any class within `Element` and children there will be at most one element (from `$elementList`) which will repeat n times.  Sometimes there is no repeating element and everything occurs a single time.  But if we are talking about a `FormField_Select` option it is clear that it will have multiple options (perhaps 0 or perhaps 1000). If we are talking about a `Form` or one of those related classes then 'Fields' is the repeating element and obviously there can be multiple fields (perhaps 0 or perhaps 1000) (a nested form could also be put in the 'fields' element).

$repElement contains the name of the element (corresponding to $HTML_X) which will be repeated.

So in `FormField_Select` we see these variables defined:

```php
        $HTML_Pre = '
            <div class="{DIV_CLASS}"> <!-- Select (name={FIELD_NAME}, id={FIELD_ID}) -->
            <label class="{LABEL_CLASS}" for="{FIELD_ID}">{LABEL_TEXT}
            <span class="{HINT_CLASS}" title="{HINT_TEXT}"></span></label>
            <br />
            <select class="{INPUT_CLASS}" id="{FIELD_ID}" name="{FIELD_NAME}">
            ',
        $HTML_Input = '
            <option value="{OPTION_VALUE}" {SELECTED}>{OPTION_LABEL}</option>
            ',
        $HTML_Post = '
            </select>
            </div> <!-- {DIV_CLASS} Select (id={FIELD_ID}, name={FIELD_NAME}) -->
            ',
        $repElement = 'HTML_Input';
```

This means that the `HTML_Pre` will occur once (with the div and the label and the select tags) and then the `HTML_Input` will occur for each item listed (with the option tag) and then the `HTML_Post` will occur once (with the closing select and div tags).

The repeating data itself is set via the `data` option (aliases are `repData`, `repeat`, `repeats`, and `repeatvalue`) with an array.  So if we wanted a select box with 'Hello' and 'Good-Bye' as the 2 options then we might set it up like this:

```php
    $myData = new Form([
        'x' => new FormField_Select([
            'data' => [
                ['id' => 1, 'Option_Label' => 'Hello'],
                ['id' => 2, 'Option_Label' => 'Good-Bye'],
            ],
            ...
        ]),
    ])
```

(The 'id' name could be changed to something else if you used the `IdField` option, but normally 'id' works if the data is coming from a database table.  The 'Option_Label', due to some "magic" that occurs, can be basically anything you want - it is the 2nd element in the array that will go in the label slot.)

You can also set the repeating data manually by means of the `setRepData()` method.

You certainly do not have to understand HOW it all works, but having a rough idea of HTML elements, MACROS for search/replace, and repeating elements will help you grasp how to use the tool more effectively.