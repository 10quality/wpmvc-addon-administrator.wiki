To install, run the following composer command:

```bash
composer require 10quality/wpmvc-addon-administrator
```

This will download the add-on files to your project.

## Setup

In your `app/Config/app.php` configuration file add the following add-on to the list:

```php
    'addons' => [
        'WPMVC\Addons\Administrator\AdministratorAddon',
    ],
```