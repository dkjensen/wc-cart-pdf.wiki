Add the following to your themes functions.php file to change the font to one that renders characters properly, e.g. Noto Sans

```
/**
* Change PDF font to Noto Sans for language support
*
* @return void
*/
function child_theme_wc_cart_pdf_before_template() {
?>

<link href="//fonts.googleapis.com/css?family=Noto+Sans:400,400i,700,700i&display=swap&subset=cyrillic,cyrillic-ext,devanagari,greek,greek-ext,latin-ext,vietnamese" rel="stylesheet">

<style>
body {
font-family: 'Noto Sans', sans-serif;
}
</style>

<?php
}
add_action( 'wc_cart_pdf_before_template', 'child_theme_wc_cart_pdf_before_template' );
```