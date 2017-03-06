There are several other ways to group fields into sub-forms within the `Form` class.

* `Form_Col` - group entities into a new column (bootstrap column)
 * set the `col_class` to things like 'col-xs-6' or 'col-md-4' as per bootstrap
 * demonstrated in `tutorial/form6b.php?id=1`
* `Form_Row` - group entities into a new row (bootstrap row)
* `Form_Well` - group entities into a well
 * demonstrated in `tutorial/form6c.php?id=1`
* `Form_Panel - group entities into a panel
 * demonstrated in `tutorial/form6c.php?id=1`
* `FormTab_Content` and `FormTab_Pane` - group entities into tabbed sections in the form
 * demonstrated in `tutorial/form6d.php?id=1`
 * take note of all the elements needed - this is a pretty minimal example and if you try to take anything out it probably won't work
    * you must have a field of type `FormField_TabToC`
    * you must have a form of type `FormTab_Contents`
    * you must have multiple forms of type `FormTab_Pane`
        * one must have `'active_tab' => 'active'` or you will not have an active tab when you load the page
        * each must have `'tab_id' => 'X'` where X corresponds to the hash key of that FormTab_Pane
        * you must initialize the FormField_TabToC field using code very similar to this:
```php
$myForm->getField('toc')->setRepData(
    $myForm->getAllFields([], ['class'=>'FormTab_Pane', 'not_only_fields'=>true])
);
```