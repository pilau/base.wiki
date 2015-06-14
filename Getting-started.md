## Pilau Init

* Start off a new project using the [Pilau Init](https://github.com/pilau/init) script. Follow the instructions there, and on-screen.

## Pages

* Some pages will have been automatically created by init.
* Create any more that are part of the basic site structure. For all basic pages:
  1. Lock them using the Lock Pages plugin.
  1. Create a constant in `functions.php` defining the ID.
* Create actual pages for CPT landing pages (see below).

## Custom post types

* Some CPTs may have been set up by Init.
* Set up others if necessary in `inc/custom-post-types.php`.
* Slugs for CPTs are usually flat, e.g. `project`. This makes for shorter URLs and avoidance of other issues with assigning CPTs to WP archive pages, e.g. when a project demands that a CPTs has multiple landing pages.
* For each CPT:
  1. Include an entry in the array in the `pilau_define_cpt_ancestors()` function. Where possible, when defining the ancestry of CPT landing pages, use constants defined in `functions.php`. This array and associated functions help situate single CPT views within the site structure, e.g. 'faking' breadcrumb trails.
  1. Add a pair of lines to `.htaccess` for when single CPT view URLs are hacked down to their root, to redirect to the landing page.