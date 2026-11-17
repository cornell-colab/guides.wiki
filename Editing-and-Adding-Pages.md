# Editing the Site
### Adding a Page
To add a page to the site, simply create a new Markdown file (.md) and add it to a page in the *pages* folder. 

#### Page Frontmatter
Each page needs YAML frontmatter at the top. You can see a template of the available frontmatter options at `pages/template.md`. The options include:

```
---
title: "TITLE FOR YOUR PAGE"
layout: page
permalink: /guides/FILENAME W/O EXTENSION
parent: FILENAME W/O EXTENSION FOR PARENT PAGE
nav_order: NUMBER
nav_enabled: true
nav_exclude: true
search_exclude: true
---
```

### Editing a Page
You can edit a page simply by adding new [Markdown-formatted](https://www.markdownguide.org/) content to the page.

#### Adding Includes
You can add include to a page by identifying the space in the page you'd like to add your include and inserting:
{% include FILENAME OF INCLUDE W/O EXTENSION %}. **Each include has its own arguments or parameters that can be included to determine what content appears. Each include in the *_includes* folder lists its parameters as a comment at the top of the file.**

#### Adding Files/Links
To avoid hotlinking, please upload any PDFs, images, scripts, videos, or other media files to the *assets* folder, within an approriately titled subfolder. Your link to said media item will then be internal to the site, rather than pulling from an external server. Because of this internal structure, you can use shortened relative paths instead of full links, e.g. `{{ site.baseurl }}/assets/img/digital-colab.png`.

When using an internal link, you must append `{{ site.baseurl }}` before the first forward-slash.

### Editing the Navigations
To edit the items available in the navigation bar on the homepage, go to `_includes/colab-navigation.html`. To edit the items available in the sidebar navigation for the Guides, you will need to edit the YAML frontmatter for an individual page.

### Editing Appearance/Aesthetics 
I recommend reaching out to Kiran to edit the CSS or SCSS for this site. Since Just the Docs relies on a Jekyll-imported Ruby gem to function, it does not have a local stylesheet that can be manipulated easily to edit the appearance of the pages.

## A Note for File-Editing
I do not recommend editing the _site, .jekyll-cache, .vscode, or other associated files. The site folder is the HTML-rendered output of Jekyll's ruby conversions, and won't actually edit the code behind the site. The .jekyll-cache and .vscode folders are just for directing Jekyll and VSCode to process the site data in specific ways.
