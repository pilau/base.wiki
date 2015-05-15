## Preprocessing

*   [Sass](http://sass-lang.com/) is the preferred Pilau preprocessor for CSS. However, the public code shouldn't rely on this, and in exceptional circumstances developers should be able to switch to LESS or something else.
*   Use [Autoprefixer](https://github.com/nDmitry/grunt-autoprefixer) in your Grunt build to avoid having to code vendor-specific prefixes.
*   Try to minimise the depth of nested rules. Nesting feels nice, visually mapping your SCSS to HTML structure, but it can lead to excessively bloated CSS. Not going more than 4 levels deep (['The Inception Rule'](http://thesassway.com/beginner/the-inception-rule)) is a good guideline.

## Classes and IDs

*   [Only use IDs where absolutely necessary](http://oli.jp/2011/ids/), e.g. targets for jump links. Generally, use classes for CSS.
*   Very roughly, follow [the BEM naming convention](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/). Class naming will never be precise in small projects, and following BEM properly seems excessive. But generally, use the block-element-modifier _order_ for class names. For example, a list could be `posts-list`, with each item in the list being `posts-item`. An item that is highlighted would also be `posts-item-highlighted`.