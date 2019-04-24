This functionality rotates around two classes: the `MediaPrinter` class allows you to save HTML tags and include media resources (like images), while the `MediaTag` class will be responsible for printing the HTML of your tags.

## Obtaining a `MediaPrinter` class
You can obtain an instance of this object in two ways.
* Directly, by the `wpfh/get_assets_manager` filter:

```
$media = apply_filters( 'wpfh/get_media_printer' , '' );
```

* Via the `Wpfh` class itself (see homepage for more data about this class):

```
$wpfh = apply_filters( 'wpfh/get_helper' , '' );
$media = $wpfh->get_media_printer();
```
***
Please note that these filters, as the other I will use in this documentation and in the code, will use a second parameter which may be `null` or an empty string. This is because A PHP notice will be triggered otherwise, since by definition a filter must have at least one parameter.
***

## Printing HTM tags
### Simple print
The simplest possible way to print a tag is via the `write_tag` method. It accepts two parameters:
* `string $tag`: the HTML tag name (e.g. `img`, `figure`, ...)
* `array $meta`: (optional) The tag data. Here you can specify the image's `src`, `srcset` and so on. Eventual JS-like "data" tags (e.g. data-src) should be provided in camel case (`dataSrc`)
```
$media = apply_filters( 'wpfh/get_media_printer' , '' );
$media->write_tag( 'img', [ 'src' => 'http://example.com/img.png', 'dataCustom' => 'my_data', 'width' => '200px' ] );
// output: <img src="http://example.com/img.png?v=12345" data-custom="my_data" width="200px" /> (the version is an example)
```

### Getting a `MediaTag`
You can get a `MediaTag` via the printer's `get_tag` method. This accepts the same arguments as the `write_tag` method described above.
This object holds the data needed to build the HTML tag. You can access and set properties as you would with a common `\stdClass`. If you echo a `MediaTag` you will have your tag printed.
```
$media = apply_filters( 'wpfh/get_media_printer' , '' );
$tag = $media->get_tag( 'img', [ 'src' => 'http://example.com/img.png' ] ); // MediaTag
$tag->class = ( true ) ? 'true_classes' : 'false_classes';
echo $tag; // output: <img src="http://example.com/img.png?v=12345" class="true_classes" />
```

### Saving tags for later use
You can save your tags inside the `MediaPrinter` object and store them for later use. To do so, you can use the `save_media` method which accepts the following arguments:
* `string $name`: the name of the media, for your reference
* `string $tag`: the HTML tag name (e.g. `img`, `figure`, ...)
* `array $meta`: (optional) The tag data

You can get the saved media as a `MediaTag` object via the `get` method, which accepts the following parameters:
* `string $name`: the name of the media
* `mixed $default`: The return value if the media isn't found. Default: `false`

You could also print the html tag automatically via the `write` method, which accepts the `$name` parameter:
```
$media = apply_filters( 'wpfh/get_media_printer' , '' );
$media->save_media( 'my_img', 'img', [ 'src' => 'http://example.com/img.png' ] );
$wpfh>write( 'my_img' ); // output: <img src="http://example.com/img.png?v=12345" />
```

## Enable media cache busting
As anticipated above, you can apply a version parameter to your medias `src` in order to help you bust the cache effectively. This can be enabled/disabled in two ways.

### Via `WP_CLI` command
There are two commands you can use.

The `wp wpfh-media-version` command accepts two parameters:
* `string $flag`: can be `on` or `off` to enable or disable the media versioning.
* `int $threshold`: (optional) the applied version expiration time in seconds.
Example usage of this would be `wp wpfh-media-version on 3600`. This will enable the media versioning and change the version tag value every hour.

The `wp wpfh-media-version-bust` which accepts no parameter, and will simply generate another version tag.

### The `.wpfh_cb` file
In case you don't have the WP Cli installed or if you do not have access to it, this plugin got you covered! You can place a `.wpfh_cb` file in your active theme main folder. This file should contain your desired tag. The plugin will read it and apply the tag to your media. Please note that this is a fallback solution, which implies that if you are managing the version tag via a WP Cli command, this file will not be taken into account. If you want to use this file, you can eventually disable the main system via the `wp wpfh-media-version off` command.