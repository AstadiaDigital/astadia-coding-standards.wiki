## CSS
Welcome to the Astadia CSS Styleguide - it's pretty rad. Before continuing, you should have a general understanding for **specificity** and the [SCSS syntax](http://sass-lang.com).

## Coding Style
All CSS documents must use **two spaces** for indentation and files should have no trailing whitespace. Unless otherwise appropriate, all CSS development should be done within SCSS in a [GruntJS](http://gruntjs.com) and [Assemble](http://assemble.io) environment.

As a rule of thumb, avoid unnecessary nesting in SCSS. At most, aim for three levels. If you cannot help it, step back and rethink your overall strategy (either the specificity needed, or the layout of the nesting).

### Spacing
* Use soft-tabs with a two space indent.
* Use double quotes.
* Use shorthand notation where possible.
* Put spaces after ```:``` in property declarations.
* Put spaces before ```{``` in rule declarations.

### Formatting
* Use hex color codes ```#000``` unless using ```rgba()```.
* Use ```//``` for single-line comment blocks (instead of ```/* */```).
* Always provide fallback properties for older browsers.
* Use one line per property declaration.
* Always follow a rule with one line of whitespace.
* Always quote ```url()``` and ```@import()``` contents.
* Do not indent blocks.

#### Example:

``` scss
.media {
  overflow: hidden;
  color: #fff;
  background-color: #000; // Fallback value
  background-image: linear-gradient(black, grey);
}
    
.media .img {
  float: left;
  border: 1px solid #ccc;
}
    
.media .img img {
  display: block;
}

.media .content {
  background: #fff url("../images/media-background.png") no-repeat;
}    
```

### Naming
All ids, classes and attributes must be lowercase with hyphens used for separation.

``` scss
// GOOD
.dataset-list {}
    
// BAD
.datasetlist {}
.datasetList {}
.dataset_list {}
```

### Comments
Comments should be used liberally to explain anything that may be unclear at first glance, especially IE workarounds or hacks.

Sass supports standard multiline CSS comments with ```/* */```, as well as single-line comments with ```//```. The multiline comments are preserved in the CSS output where possible, while the single-line comments are removed. 

``` scss
.prose p {
  font-size: 1.1666em // 14px / 12px;
}
    
.ie7 .search-form {
/*
  Force the item to have layout in IE7 by setting display to block.
  See: http://reference.sitepoint.com/css/haslayout
*/
  display: inline-block;
}
```

### Modularity and specificity

Try keep all selectors loosely grouped into modules where possible and avoid having too many selectors in one declaration to make them easy to override.

* **Good** candidates for ids: header, footer, modal popups.
* **Bad** candidates for ids: navigation, item listings, item view pages (ex: issue view).

``` scss
// Avoid
ul#dataset-list {}
ul#dataset-list li {}
ul#dataset-list li p a.download {}
```

Instead here we would create a dataset "module" and styling the item outside of the container allows you to use it on it's own e.g. on a dataset page:

``` scss
.dataset-list {}
.dataset-list-item {}
.dataset-list-item .download {}
```

In the same vein use classes make the styles more robust, especially where the HTML may change. For example when styling social links:

``` scss
<ul class="social">
  <li><a href="">Twitter</a></li>
  <li><a href="">Facebook</a></li>
  <li><a href="">LinkedIn</a></li>
</ul>
```

You may use pseudo selectors to keep the HTML clean:

``` scss
.social li:nth-child(1) a {
  background-image: url(twitter.png);
}
 
.social li:nth-child(2) a {
  background-image: url(facebook.png);
}
    
.social li:nth-child(3) a {
  background-image: url(linked-in.png);
}
```

However this will break any time the HTML changes for example if an item is added or removed. Instead we can use class names to ensure the icons always match the elements (Also you'd probably sprite the image :).

``` scss
.social .twitter {
  background-image: url(twitter.png);
}
    
.social .facebook {
  background-image: url(facebook.png);
}
   
.social .linked-in {
  background-image: url(linked-in.png);
}
```
Avoid using tag names in selectors as this prevents re-use in other contexts.

``` scss
// Cannot use this class on an <ol> or <div> element 
ul.dataset-item {}
```

Also IDs should not be used in selectors as it makes it far too difficult to override later in the cascade.

``` scss
// Cannot override this button style without including an ID
.btn#download {}
```

## File Organization

In general, the CSS file organization should follow something like this:

```
styles
├── components
│   ├── comments.scss
│   └── listings.scss
├── globals
│   ├── browser_helpers.scss
│   ├── responsive_helpers.scss
│   └── variables.scss
├── plugins
│   ├── jquery.fancybox-1.3.4.css
│   └── reset.scss
├── sections
│   ├── issues.scss
│   └── profile.scss
└── shared
    ├── forms.scss
    └── markdown.scss
```