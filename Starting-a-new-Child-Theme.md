This is temporary housing for a number of things that will eventually be their own things. Things.

Please see

- [[Starting a new project]]
- [[Customizing CSS in a child theme]]
- [[Code patterns]]
- [[Responsive tools for SASS]]
- [[Responsive tools for PHP]]

for information that no longer lives here.

# 2. How Responsi Is Set Up

- Explain folder structure of where all the files live
  - Give a detail for every single file??

- Explain Customizer (layout, branding, fonts, etc)
- Coding Standards
- Our grid -- how cols work, etc.
- Our variables
- Explain how things are structured in markup.
- Define specific classes/ids, etc.
- Templates
  - We've separated out much of the logic for templates into the template-parts directory
  - Template hierarchy templates (like archive.php, index.php, single.php, etc..) still live in the root directory.
  - Page templates (like calendar.php, profiles.php, no-sidebars.php, etc...) live in a page-templates directory, and some point into the template-parts directory.

- Do we need to actually list out the templates/parts
  - Template parts
    - content.php
    - content-single.php
    - etc.

  - List of additional, less obvioius templates:
    - single calendar
    - single profile
    - single profiles
    - archive

  - Plugin output-specific templates
    - Calendar Widget Formats
    - Profile Shortcode Formats

- General Page Layout:
  - How each page is put together
  - Header:
    - Branding
    - Navigation - Navigation changes -- not just through widget ??
    - Breadcrumbs
    - Search

  - \*Content Banner
    - window-width lives in the header
    - page-width lives in the template, \*above the get\_template\_part(content...
    - content-width lives in the content-\_\_\_\_.php files within the template-parts directory

  - Content
  - Sidebars
  - Footbar
  - Footer
    - Branding
    - Text Area
    - Social media

# 3. Other Common Responsi Child Theming Activities

- Changing layout/branding/etc…
  - Many Customizer options are gone. These are now defined with constants in your child theme's function file.
    - An example of defining a constant is: define( 'BU\_BRANDING\_TYPE', 'logotype' );
    - To see more examples, see the functions file in the responsive-child-starter theme.
    - For a complete list of constants available, see the Responsive Framework Wiki.

- Customizing the selected header layout
  - copy and edit your template-parts/header-\*.php

- Adding a Content Banner Position / Enabling Captions
- Adding more CSS or JS files
  - CDN?
  - In the functions file, not the header!
  - Register & Enqueue a script/style
    - Define whether to have it in the header or footer

  - Enqueueing them on only a certain template or page type

- Adding images, icons, sprites, and fonts
  - CDN fonts

- Change the widget limits - https://github.com/bu-ist/responsive-framework/blob/develop/inc/extras.php#L139-L142
- Customizing the homepage
  - Creating a font-page.php...

- Backendy things
  - Adding custom metaboxes
  - Adding custom sidebars/footbars
  - Adding shortcodes

- Other general: ??
  - Content in content box and sidebars
  - Shortcodes
    - BUniverse
    - collapsibles
    - list child pages
    - images and captions

  - embedding MAPS!!!!!!!!
  - comments (hardly anyone uses these)
  - Adding slideshows
  - connecting profiles/other content in sidebars

- Plugins:
  - Profiles
    - single profile
    - overriding profile formats

  - Taxonomies
    - single tax

  - Slideshow
  - Course Feeds
  - Publications or editorial … whatever it's called
  - BU Post details
    - thumbnail function

  - Calendar
    - overriding calendar formats