You can extend every part of this plugin and customize its settings. There is an object, `\Wpfh\WpfhConfig::class`, which is instantiated on the `plugins_loaded` WP hook. This class registers the following filters:

* `wpfh/get_config`: returns the current configuration
* `wpfh/merge_config`: allows you to override the default configuration, or to add new values
* `wpfh/get_config_object`: returns the `\Wpfh\WpfhConfig::class` instance.


## Default settings
| Setting name                 | Description                                       | Default value                |
| ---------------------------- | ------------------------------------------------- | ---------------------------- |
| `wpfh_init_hook`             | The hook in which the helper will be instantiated | `after_setup_theme`          |
| `wpfh_helper_class`          | The namespace of the wrapper                      | `\Wpfh\Wpfh::class`          |
| 'wpfh_assets_manager_class'  | The namespace of the assets manager               | `\Wpfh\Assets\AssetsManager::class` |
| `wpfh_assets_observer_class` | The namespace of the asset observer               | `wpfh_assets_observer_class` |