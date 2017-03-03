## How do I change what happens when someone logs in or logs out or etc?

If you just want to change the page to which they will be redirected, go into "settings" (users/admin_settings.php) and click on the "Redirects" tab and make the changes there.

If you want to do some custom action that is more complicated than just redirecting to a new page then you can edit the respond() method in the file users/local/Classes/StateResponse.php. You will probably want to look in users/us_core/Classes/StateResponse.php first to make sure that you continue to do any of what is already happening there (perhaps using parent::respond() at the beginning or end of your defined method).

There are several "states" that you can respond to using this:

* Login (what happens after the user logs in)
 * default is to go to the referrer page (where the user was trying to go before they were redirected to the login page) if it exists and if it doesn't exist to `profiles.php`
 * note that you can turn off this referral redirection with a separate setting in the database (`admin_settings.php`)
* Logout (what happens after the user logs out)
 * default is to go to `index.php`
* DenyNoLogin (the user tried to access a page that requires a login but they were not logged in)
 * default is to go to `login.php`
* DenyNoPerm (the user tried to access a page that requires a certain login; they were logged in but they don't have permission to access that page)
 * default is to go to `index.php`
* Blocked (the user has been blocked and therefore cannot access any pages)
 * default is to go to `blocked.php`

The normal response to each of these states is simply to redirect to a given page, as configured in the `settings` table in the database. The Login state has a slightly more complicated response because if the user was trying to access page X when they were sent to the login stage then after successful login they are sent to page X rather than to the page configured in the `settings` table.