## How do I change what happens when someone logs in or logs out or etc?

If you just want to change the page to which they will be redirected, go into "settings" (users/admin_settings.php) and click on the "Redirects" tab and make the changes there.

If you want to do some custom action that is more complicated than just redirecting to a new page then you can edit the respond() method in the file users/local/Classes/StateResponse.php. You will probably want to look in users/us_core/Classes/StateResponse.php first to make sure that you continue to do any of what is already happening there (perhaps using parent::respond() at the beginning or end of your defined method).

There are several "states" that you can respond to using this:

* Login (what happens after the user logs in)
* Logout (what happens after the user logs out)
* DenyNoLogin (the user tried to access a page that requires a login but they were not logged in)
* DenyNoPerm (the user tried to access a page that requires a certain login; they were logged in but they don't have permission to access that page)
* Blocked (the user has been blocked and therefore cannot access any pages)