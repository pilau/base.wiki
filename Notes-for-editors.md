* [Excluding pages](#excluding-pages)

## Excluding pages

There's often pages (e.g. 'thankyou' pages for form submissions) that shouldn't be indexed by search engines, included in navigation and site maps, etc. For any page like this, we use the WordPress SEO plugin by Yoast. Find the SEO box on the page's edit screen, and go to the **Advanced **tab. For **Meta Robots Index**, select 'noindex'. This will tell search bots to ignore the page, and exclude it from the Google XML sitemap. Pilau code will also pick up on this setting, and exclude it from navigation and user-facing site maps.