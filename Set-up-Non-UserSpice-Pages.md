UserSpice, out of the box, has a lot of functionality built in. But it is not a stand-alone system - it is designed as a tool to help you set up your own web-site or pages while UserSpice handles the headache of users and groups and page protection and all that. So probably as soon as you have installed UserSpice you are going to want to start creating your own pages - this page describes how to do that.

There are at least 3 ways to go about setting up your non-UserSpice pages. Let's look at them from most preferred to least preferred:

## METHOD 1. Maximize UserSpice leverage by simplifying your forms and leaning on UserSpice while keeping separation of your app from UserSpice.

Choose a directory where you want your pages to be found. This could be in the document root if yourpage.php is going to be accessed by `www.example.com/mypage.php` or it could be in a directory of your choice (for instance, `mywebapp/`) if you are going to access it by `www.example.com/mywebapp/mypage.php`. Ideally this directory would be specified in your `alt_dev_path` configuration key in `local/config.php`. Other directories such as language/ or forms/ will be created underneath this directory.

Copy one of the pages from the UserSpice page directory (usually `users/`) into your new directory (specified above) and name the script what you want your page to be named. So, for instance, you might copy `users/admin_user.php` into `mywebapp/mypage.php` to have a new page named mypage.php which is accessed as `http://www.example.com/mywebapp/mypage.php`.  Edit that file and replace "admin_user" with "mypage" (or whatever you have named your page).

When you are finished your page will look something like this (note the `$formName = 'mypage.php';` on the 2nd line):

    <?php
    $formName = 'mypage.php';
    #$enableMasterHeaders = $enableMasterFooters = true;
    require_once 'C:/wamp/www/UserSpice5-Dev/users/z_us_root.php';
    require_once US_ROOT_DIR.'us_core/master_form.php';

(Once the page is created you can move or copy it anywhere you want to change the structure of your site.)

Now choose a directory where you want your simplified forms to be found - this is only accessed via `include()` and so can be anywhere you want it to be. For our purposes we will assume you are going to put simplified forms in `mywebapp/forms/` and that this directory is found on the disk at `c:/wamp/www/mywebapp/forms/` (if your system was linux it might look more like `/etc/html/mywebapp/forms`). Edit your `users/local/config.php` script and find the lines that look like this:

        'forms_path' => [US_ROOT_DIR.'local/forms/',
                         US_ROOT_DIR.'us_core/forms/'],

You will add your directory to the start of this list like this:

        'forms_path' => ['c:/wamp/www/mywebapp/forms/',
                         US_ROOT_DIR.'local/forms/',
                         US_ROOT_DIR.'us_core/forms/'],

The order is not that important. The only time it will make a difference is if you have pages that are named exactly the same in these directories - in that case the first one that UserSpice finds it will use.

Now create a simplified form in that directory with the exact same name as the page you created (`myform.php` in our example) and the form content you desire. All UserSpice headers and footers and navigation and functionality will automatically be available to you and your look-and-feel will be consistent across all pages set up like this.

To create another page you simply repeat the process: copy the page file and edit the `$formName` line and then create a new simplified form in the directory you created.

## METHOD 2. Maximize UserSpice leverage by simplifying your forms and leaning on UserSpice and don't worry if your pages and UserSpice pages get mixed up

As in METHOD 1, copy the page from users/admin_pages.php to wherever you want it and edit the line that sets $formName to match the name of the new page.

(Once the page is created you can move or copy it anywhere you want to change the structure of your site.)

Instead of creating a new forms/ directory and editing your config.php script to look there, just put your simplified forms in `users/local/forms/`.

For a relatively small site (20 or 25 pages or less) this will not cause problems. If you think that your site may grow larger then it would be good to maintain a clearer distinction between your forms and UserSpice forms.

## METHOD 3. Use classic PHP and HTML coding rather than having UserSpice headers and footers and navigation and etc. brought in.

Simply create a page in the location you desire which is self-contained with the form and whatever headers and footers and navigation and etc. you wish to have. Feel free to `include()` scripts from us_core/includes or not. These 7 lines (with your form in between) would provide a normal UserSpice header and footer and navigation:

    <?php
    require_once 'init.php';
    require_once pathFinder('includes/header.php');
    if (!securePage($_SERVER['PHP_SELF'])) { die(); }
    checkToken();

    ... (the rest of your form)
    
    <?php require_once pathFinder('includes/page_footer.php'); ?>
    <?php require_once pathFinder('includes/html_footer.php');  ?>

If you don't want UserSpice's headers and navigation but do wish to use UserSpice's capabilities for page access control then you will want to include at least these lines at the top of every page:

    <?php
    require_once 'init.php';
    if (!securePage($_SERVER['PHP_SELF'])) { die(); }

Note that if you do not use the headers and navigation from UserSpice then the look-and-feel of UserSpice pages will probably be different from the pages you create, creating a potential inconsistency of user interface within your site. This is just something to be aware of.