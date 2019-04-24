This plugin registers a few options which are managed by the `Wpfh\WpfhOptions` class. Please note that the said option will be deleted after the plugin uninstall.

## Obtaining and using an instance of `WpfhOptions`
You can do so via the 'wpfh/get_options' filter:
```
$options = apply_filters( 'wpfh/get_options', '' );
```

You can get an option via the `get` method, which accepts the following parameters:
* `string $option_name`: the name of the option you need
* `mixed $default`: (optional) the return value if the option is not found

You can set an option via the `set` method, which accepts the following parameters:
* `string $option_name`: the name of the option you need
* `mixed $value`: the value for your option
* `bool $save`: (optional) Default: false. Set it to true to update the option in your database

***
Please note that these filters, as the other I will use in this documentation and in the code, will use a second parameter which may be `null` or an empty string. This is because A PHP notice will be triggered otherwise, since by definition a filter must have at least one parameter.
***

## Media group
| Name                  | Type    | Default value |
|-----------------------|---------|---------------|
| `enable_version`      | boolean | false         |
| `version_tag`         | string  | empty string  |
| `auto_bust_threshold` | integer | 0             |
| `auto_bust_interval`  | integer | 0             |