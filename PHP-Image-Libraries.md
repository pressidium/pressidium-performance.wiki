GD and Imagick are two popular PHP libraries used for image processing and manipulation. Both libraries offer a range of functionalities. Quality, performance, as well as availability on the server depending on the hosting environment may vary between the two.

![Image optimization](https://github.com/user-attachments/assets/2b52f6c1-bb4e-48c9-8eab-8c544cf9fd6d)

> [!NOTE]
> The Pressidium Performance plugin will **automatically use either GD or Imagick** based on the server configuration. **You can also prioritize one over the other** in the plugin settings.

The plugin does not directly interact with these libraries, but rather relies on the built-in WordPress abstractions: [`WP_Image_Editor_GD`](https://developer.wordpress.org/reference/classes/wp_image_editor_gd/) and [`WP_Image_Editor_Imagick`](https://developer.wordpress.org/reference/classes/wp_image_editor_imagick/).

## PHP-GD

[PHP-GD](https://www.php.net/manual/en/book.image.php) is a PHP extension that uses the GD library for image processing. The extension provides a wide range of functions for creating, manipulating, and saving images in various formats. It is included in most PHP distributions by default, and is widely supported and available on most hosting environments.

To use PHP-GD you either need to install `libgd` or use the bundled GD library that ships with PHP.

For more information on how to install and configure PHP-GD, refer to the [official documentation](https://www.php.net/manual/en/image.installation.php).

## PHP-Imagick

[PHP-Imagick](https://www.php.net/manual/en/book.imagick.php) is a PHP extension that uses the ImageMagick library for image processing. The extension provides a wide range of functions for creating, manipulating, and saving images in various formats. It is not bundled with PHP and may not be available on all hosting environments, so it may require additional installation and configuration on the server.

To use PHP-Imagick you need to have `ImageMagick` installed on your server along with the PHP extension.

For more information on how to install and configure PHP-Imagick, refer to the [official documentation](https://www.php.net/manual/en/imagick.installation.php) and the [PECL page](https://pecl.php.net/package/imagick).

## Useful links

* [PHP: GD - Manual](https://www.php.net/manual/en/book.image.php)
* [PHP: ImageMagick - Manual](https://www.php.net/manual/en/book.imagick.php)
* [PECL :: Package :: imagick](https://pecl.php.net/package/imagick)
* [ImageMagick](https://imagemagick.org/)
