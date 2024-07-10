There are various server / WordPress configurations that can interfere with how images are loaded into the PDF. 

Behind the scenes, WC Cart PDF uses the [mPDF](https://github.com/mpdf/mpdf) library. The following are some configuration options we can try to get the images loading properly.

---

Add the following to **wp-config.php** file:

```php
define( 'WC_CART_PDF_THUMBNAIL_COMPATIBILITY', true );
```

If that does not work, add the following to **wp-config.php** file to display the PDF as HTML:

```php
define( 'WC_CART_PDF_DEBUG', true );
```

Then check the HTML to ensure the `<img src="https://example.com" />` image URL is accessible.

If confirmed the image URL is accessible, remove the previous debugging constant, and try uncommenting some of the options below, adding the following to your child theme **functions.php** file:

```php
add_filter( 'wc_cart_pdf_mpdf', function ( $mpdf ) {
	// Try changing the user agent
	// $mpdf->curlUserAgent = 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.114 Safari/537.36';

	// If the above does not work, try this:
	// $mpdf->curlUserAgent = '';

	// Allow unsafe SSL requests
	// $mpdf->curlAllowUnsafeSslRequests = true;

	// Throw an exception/error for image errors, this can help with troubleshooting
	// $mpdf->showImageErrors = true;
	
	return $mpdf;
}, 50 );
```

If that does not work either, we can try changing the mPDF temp directory:

```php
add_filter( 'wc_cart_pdf_mpdf_args', function( $args ) {
    $args['tempDir'] = get_temp_dir();
   
    return $args;
} );
```


Finally, lets try changing the image URLs to absolute paths, add the following snippet to your child theme **functions.php** file:
```php
/**
 * Replace image URLs with local paths in the cart PDF.
 * 
 * @param string $content The cart PDF content.
 * @return string
 */
add_filter( 'wc_cart_pdf_content', function( $content ) {
	$wp_upload_dir = wp_upload_dir();

	$content = str_replace( $wp_upload_dir['baseurl'], $wp_upload_dir['basedir'], $content );

	return $content;
} );
```