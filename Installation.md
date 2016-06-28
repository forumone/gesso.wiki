## Installation

1.  Place the Gesso theme in your site’s theme directory.
    (e.g., sites/all/themes/gesso) Read documentation on
    [installing themes](https://drupal.org/getting-started/install-contrib/themes)
    for more information.

2.  Because Gesso is a starter theme, it is not meant to be used directly.
    Instead, you should rename the Gesso directory or copy its contents to a new
    custom theme directory.

    The easiest way to accomplish this is to use [Drush](https://github.com/drush-ops/drush).
    Type `drush gesso --help` for more information.

    If you can’t use Drush, then manually replace all instances of 'gesso'
    within this directory with a machine-readable name of your choice, including
    folder names, filenames, and all occurences within files. This custom name
    must start with a letter and may only contain lowercase letters, numbers,
    and underscores.

3.  Edit the .info file and update the theme name and description. You can also
    change the screenshot image (images/screenshot.png) shown on the Appearance
    admin page.

