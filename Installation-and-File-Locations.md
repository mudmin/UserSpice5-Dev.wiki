By default pages within UserSpice will be accessed via a link that looks like this:

    http://www.example.com/users/USERSPICEPAGE.php

where `www.example.com` is your domain and `USERSPICEPAGE` is the name of the specific page being accessed.

However, this is completely configurable during installation.

Directories for UserSpice:
* UserSpice Root Directory (see [US_ROOT_DIR Constant](Constants#us-root-dir))
 * FILE: [z_us_root.php](Files-And-Directories#user-content-file-z-us-rootphp)
 * FILES: admin.php, admin_user.php, admin_users.php, admin_group.php, admin_groups.php, etc. (see [Pages](Files-And-Directories#pages))
 * DIRECTORY: [core/](Files-And-Directories#core-dir)
    If at all possible you should avoid making changes to directories and folders within the core/ directory. If you make changes then any future updates of UserSpice will become very problematic for you.
 * DIRECTORY: [local/](Files-And-Directories#local-dir)
    Feel free to make customization changes to directories and folders within the local/ directory. That's what it's for.
