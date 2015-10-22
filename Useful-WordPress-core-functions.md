If you want to do something, always check the core first! This page is intended as a cumulative collection of useful functions in the WordPress core. If you can't find what you need here, still check the core before using a snippet or rolling your own.

## Returning simple values

Useful when creating filters to override core functionality, and you just need the filter to return a simple value.

*   `__return_empty_array()`
*   `__return_false()`
*   `__return_true()`
*   `__return_null()`
*   `__return_zero()`

## Strings

*   [`wp_trim_words( $text, $num_words = 55, $more = null )`](http://codex.wordpress.org/Function_Reference/wp_trim_words) - Trims text to a certain number of words and returns the trimmed text
*   [`wpautop( $text, $br = true )`](http://codex.wordpress.org/Function_Reference/wpautop) - Changes double line-breaks in the text into HTML paragraphs

## URLs

*   [`add_query_arg(  $param1, $param2, $old_query_or_uri )`](http://codex.wordpress.org/Function_Reference/add_query_arg) - Add a query string variable to a URL
*   [`remove_query_arg( $key, $query )`](http://codex.wordpress.org/Function_Reference/remove_query_arg) - Strips a query string variable from the URL
*   [`url_to_postid(  $url )`](https://codex.wordpress.org/Function_Reference/url_to_postid) - Converts a post URL into the post ID


## Conditionals

*   [`in_the_loop()`](http://codex.wordpress.org/Function_Reference/in_the_loop)

## Templates

*   `status_header()` - Set HTTP status header
*   [`locate_template( $template_names, $load = false, $require_once = true )`](http://codex.wordpress.org/Function_Reference/locate_template) - Find and maybe load a template. You can give a list of fall-backs.

## Media

*   [`media_sideload_image( $file_url, $post_id, $desc = null )`](http://codex.wordpress.org/Function_Reference/media_sideload_image)` - Download an image from the specified URL and attach it to a post

## Essential Codex reference

*   [Function Reference](http://codex.wordpress.org/Function_Reference)
*   [Template Tags](http://codex.wordpress.org/Template_Tags) (theme template output functions)
*   [Conditional tags](http://codex.wordpress.org/Conditional_Tags)
*   [wpdb class](http://codex.wordpress.org/Function_Reference/wpdb_Class) (use where possible for any interaction with the database)
*   [WP_Query class](http://codex.wordpress.org/Function_Reference/WP_Query) (the guts of The Loop and other post-related queries)