# Views in PlantConnectome

All views (i.e., webpages) are HTML files in the `templates` folder of the application's root directory.  Different views are rendered during runtime depending on the route accessed via the Flask function `render_template()`.  Each view also contains placeholder variables enclosed in double curly braces (e.g., `{{ test_variable }}`) and other Jinja2 (i.e., Flask's template rendering engine) syntax to render each webpage's contents.

Otherwise, depending on the view in question, different dependencies or content may also be dynamically rendered using vanilla JavaScript (accessible in the `static/js` directory) and included in the view via the function `url_for()` in a `<script>` tag with the `defer` attribute.

## Overall Structure of PlantConnectome's Views

All views in PlantConnectome are extensions of a template view `base.html`.  The template `base.html` contains four blocks that may be overridden or inherited to suit each view's purposes: 

1.  `dependencies`

    This block is used to import any JavaScript, CSS, or miscellaneous items (e.g., CDNs) that the view in question depends on to function normally.  By default, this block will import jQuery and FoundationCSS' CSS and JavaScript files (stored in the `static` folder of the application's root directory).

1.  `navbar`

    This block contains the header of the application.

1.  `content`

    This is an empty block that is meant to be overridden in subsequent extensions of `base.html`.

1.  `footer`

    This block contains the application's footer.

Because of the above, all other views in the `templates` folder will begin with the line `{% extends "base.html" %}` to indicate that the view is an extension of `base.html`.  In most cases, a phrase `{{ super() }}` is also used in the `dependencies` block of most views to not only import jQuery and FoundationCSS CSS and JavaScript, but also include other files needed for the view to function normally.