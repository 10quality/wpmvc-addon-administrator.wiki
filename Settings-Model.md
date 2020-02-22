Settings are managed in a settings model, this model will also auto-generate admin pages based on the settings defined.

A setting model is an extension of the [Option Model](https://www.wordpress-mvc.com/v1/models/option-models/); a project can hold multiple settings models if needed.

## Create a new Option model

Since this is basically an [Option Model](https://www.wordpress-mvc.com/v1/models/option-models/), the model can be created using the following [WordPress MVC](https://www.wordpress-mvc.com) command:
```dash
php ayuco create optionmodel:{model name} {model id}
```

In example:
```dash
php ayuco create optionmodel:Settings myapp_settings
```

Once the model is created, it will look like:
```php
use WPMVC\MVC\Traits\FindTrait;
use WPMVC\MVC\Models\OptionModel as Model;

class Settings extends Model
{
    use FindTrait;
    /**
     * Property id.
     * @var string
     */
    protected $id = 'myapp_settings';
}
```

## Convert to a Settings model

To convert it into a **Settings** model, it will need the following modifications:

* Replace `use WPMVC\MVC\Models\OptionModel` for `use WPMVC\Addons\Administrator\Abstracts\SettingsModel`.
* Add `use WPMVC\Addons\Administrator\Traits\SettingsTrait` and use the trait.
* Add `const` ID nad use it on property `$id`.
* Add the protected `init()` method.

```php
use WPMVC\MVC\Traits\FindTrait;
use WPMVC\Addons\Administrator\Traits\SettingsTrait;
use WPMVC\Addons\Administrator\Abstracts\SettingsModel as Model;

class Settings extends Model
{
    use FindTrait, SettingsTrait;
    /**
     * Constant id.
     * @var string
     */
    const ID = 'myapp_settings';
    /**
     * Property id.
     * @var string
     */
    protected $id = self::ID;
    /**
     * Initializes.
     */
    protected function init()
    {
        // TODO
    }
}
```

## Basic properties

Inside the `init()` method add a title and a description (optional) to your settings, in example:

```php
// Name space and use statement...

class Settings extends Model
{
    // Class properties...

    protected function init()
    {
        $this->title = __( 'My App Settings', 'my-domain' );
        $this->description= __( 'My App plugin configuration and settings.', 'my-domain' );
    }
}
```
