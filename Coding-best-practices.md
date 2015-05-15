*   [General](#general)
*   [Documentation](#docs)
*   [Theme file naming](#file-naming)
*   [WordPress / PHP code](#wordpress-php)
*   [HTML](#html)
*   [JavaScript / jQuery](#javascript)
*   [CSS](#css)
*   [Images](#images)

## General

*   Where possible, follow the [WordPress Coding Standards](http://codex.wordpress.org/WordPress_Coding_Standards).

## Documentation

*   If code is based on or inspired by something else, give a URL for reference.
*   If you put a bit of research into a decision, try to briefly explain the reasoning in documentation, and give references where necessary.
*   For closing braces of long functions, classes, etc. in PHP, include a comment giving the name of the function.
*   Likewise in HTML, indicate the `id` of a closing tag (especially if the opening tag is in another template file!).
*   Use inline comments to document HTML, but put lengthy explanations or comments that shouldn't be output to the client inside PHP blocks, so they're stripped out server-side.

## Theme file naming

*   **Home page** - `front-page.php`
*   **Custom Page Templates** - `page_[template_slug].php` (use an underscore after "page" to distinguish these templates from templates for pages by slug, which use a dash; also, remember the `/* Template Name: Template name */` comment at the top)
*   **Try to avoid using slugs and IDs in page template names.**

## WordPress / PHP code

*   Use WP caching mechanisms ([Transients API](http://codex.wordpress.org/Transients_API) or [Object Cache](http://codex.wordpress.org/Class_Reference/WP_Object_Cache)) where necessary, but remember that the WP caches extensively. Try to check if you actually need to cache.
*   If you roll your own caching, build in a mechanism to refresh the cache when `?refresh=1` is appended to the URL.
*   **Always** sanitize output and validate input! Learn the [WP core validation functions](http://codex.wordpress.org/Data_Validation) for these operations thoroughly. Learn from [Mark Jaquith](http://wordpress.tv/2011/01/29/mark-jaquith-theme-plugin-security/) (video).
*   Get in the habit of using the [WP translation functions](http://codex.wordpress.org/I18n_for_WordPress_Developers#Introduction_to_Gettext) `_e()` and `__()`. Not essential, but easy to make it easy with editor shortcuts, and good future-proofing.
*   Place `add_action` or `add_filter` _before_ the function being hooked. This makes code more readable, as it's clear without scrolling all the way to the end of the function that it's intended to be hooked.

## HTML

*   Use HTML5, semantic where possible - but don't overthink it.

## JavaScript / jQuery

*   Generally, use jQuery - but be aware of instances where plain JavaScript may be better.
*   Learn how to [optimise jQuery selectors](https://learn.jquery.com/performance/optimize-selectors/).
*   In event handlers, open with `var el = $( this )`, to re-use instead of repeatedly selecting `$( this )`.
*   For event handlers which only apply at certain screen widths, attach the event anyway and immediately inside, use the `pilau_vw_*` vars to test whether to proceed. Better than attaching / removing event handlers as breakpoints are crossed.

## CSS

*   See 