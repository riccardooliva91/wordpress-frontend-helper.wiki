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
The simplest possible way to print a tag is via the `write_tag` method. It accepts two parameters:
* `string $tag`: the HTML tag name (e.g. `img`, `figure`, ...)
* `array $meta`: (optional) The tag data. Here you can specify the image's `src`, `srcset` and so on. Eventual JS-like "data" tags (e.g. data-src) should be provided in camel case (`dataSrc`)
```
$media = apply_filters( 'wpfh/get_media_printer' , '' );
$media->write_tag( 'img', [ 'src' => 'http://example.com/img.png', 'dataCustom' => 'my_data', 'width' => '200px' ] );
// output: <img src="http://example.com/img.png" data-custom="my_data" width="200px" />