## PHP - minor tasks

1.  Is there a [built-in PHP function](http://www.php.net/manual/en/funcref.php) for it?
2.  Is there something in the WordPress core to do it? Check the [Useful core functions](http://pilaubase.com/docs/useful-core-wordpress-functions/) page.
3.  If there's nothing there, check the Codex and have a rummage through the core. You might be surprised!
4.  Of course, check the Pilau theme functions - especially in `inc/lib.php`.
5.  Failing that, if it's a minor task, search for a Pilau snippet on [GitHub Gist](https://gist.github.com/). Say you're trying to do something with arrays. Search for "pilau array" - you'll recognize our official snippets from the user who posted.
6.  Expand your search on Gist, then maybe Google. You may find a starting point, at least.
7.  No luck? OK, you're on you're own!
8.  If you end up writing something yourself, test thoroughly and post it as a Gist. Remember to prefix functions with `pilau_`.

## PHP - bigger tasks

1.  Check for a gist. You might find a big one.
2.  Is there a reputed plugin that does what you need? Try to weigh up the pros and cons of bloat (if the plugin does much more than needed) versus saving development time.
3.  If there's nothing out there, consider whether the functionality can be written as a new plugin, or if it's so project-specific you'll add it to the theme. Prioritize the creation of a plugin, and try to make it re-usable - but sometimes you may have to just write project-specific code.

## CSS & JavaScript

1.  As ever, check for a gist before Googling or rolling your own.
2.  For JavaScript, search for jQuery plugins.

## Should the code go into the Starter theme?

Whether you find yourself using the same gist in different projects, or a new bit of code (in a plugin or the theme) strikes you as incredibly useful, consider whether it could go in the core Pilau Starter theme code. Pilau team members can discuss with the rest of the team. Anyone else can fork Starter on GitHub and submit a pull request, or just [contact](/contact/) us.