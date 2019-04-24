You can extend every part of this plugin and customize its settings. There is an object, `\Wpfh\WpfhConfig::class`, which is instantiated on the `plugins_loaded` WP hook. This class registers the following filters:

* `wpfh/get_config`: returns the current configuration
* `wpfh/merge_config`: allows you to override the default configuration, or to add new values
* `wpfh/get_config_object`: returns the `\Wpfh\WpfhConfig::class` instance.

The configuration is registered as an associative array.

## Default settings
| Setting name                 | Description                                       | Default value                |
| ---------------------------- | ------------------------------------------------- | ---------------------------- |
| `wpfh_init_hook`             | The hook in which the helper will be instantiated | `after_setup_theme`          |
| `wpfh_helper_class`          | The namespace of the wrapper                      | `\Wpfh\Wpfh::class`          |
| `wpfh_assets_manager_class`  | The namespace of the assets manager               | `\Wpfh\Assets\AssetsManager::class` |
| `wpfh_assets_observer_class` | The namespace of the asset observer               | `\Wpfh\Assets\AssetObserver::class` | 
| `wpfh_media_printer_class`   | The namespace of the media printer                | `\Wpfh\Media\MediaPrinter::class`   | 
| `wpfh_media_tag_class`       | The namespace of the media tag                    | `\Wpfh\Media\MediaTag::class`       |
## Overriding configuration
In order to override the default configuration, you must apply the filters above using the `plugins_loaded` hook. The new values must be passed in as an associative array. If, for example, you want to initialize the helper on the `wp_print_scripts` hook, you can do it so this way:

```
add_action( 'plugins_loaded', function() {
    $config = apply_filters( 'wpfh/merge_config', [ 'wpfh_init_hook' => 'wp_print_scripts' ] );
} );
```
or, similarly:
```
add_action( 'plugins_loaded', function() {
    $config = apply_filters( 'wpfh/get_config_object', '' );
    $config->merge_config( [ 'wpfh_init_hook' => 'wp_print_scripts' ] );
} );
```

## Extending classes
As you may have imagined, you can specify different namespaces/class names to use in place of `AssetsManager`, `AssetObserver` or the `Wpfh` wrapper itself. However, there are some rules you should respect:

* Your custom classes *must* extend the default ones, and should keep their signature and implement a `build` static method, which will be used to instantiate a singleton. Of course, you can keep the default parent class one. Not extending the default classes will trigger a `Wpfh\Exceptions\InvalidConfiguration::class` exception.
* You should not instantiate the wrapper before `plugins_loaded`. Doing so will cause a `Fatal error: Call to a member function merge_config() on array`
* You will probably want to stay between the `after_setup_theme` and the `wp_print_scripts` hooks, which is a timelapse where you can still manipulate styles and scripts without having them printed on your pages.