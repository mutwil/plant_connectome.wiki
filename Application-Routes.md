# Routing in PlantConnectome

As PlantConnectome is a Flask application at heart, all route handlers are essentially functions.  PlantConnectome's routes are defined using a decorator or the `.add_url_rule()` method.

Nonetheless, it may still be beneficial to understand the design principles behind PlantConnectome's routes lest more routes are introduced in the future.

## Overview

Routing in PlantConnectome is generally divided up into one of three blueprints.  Note that a **blueprint** is Flask terminology for a "section" of an application - each of the following files are Python modules in their own right:

1. `author_search.py`
1. `term_searches.py`
1. `title_searches.py`

All of the above modules are stored in the `routes` folder of the application's root directory.  The following section of `app.py` imports blueprints from the aforementioned modules:

```python
from routes.author_search import author_search
from routes.term_searches import term_searches
from routes.title_searches import title_searches
``` 

In the main application file `app.py`, the above blueprints are imported as Python modules before they are registered as blueprints in the Flask application with the `.register_blueprint()` method.  Note that `app` represents the Flask application (that's been instantiated with `app = Flask(__name__)`:

```python
app.register_blueprint(author_search)
app.register_blueprint(term_searches)
app.register_blueprint(title_searches)
```

Dividing PlantConnectome's routes up into multiple blueprints avoids bloating in the main `app.py` file and also makes the code more maintainable in the long run (as mentioned previously).  The main `app.py` file also contains three trivial routes `/`, `/help`, and `/features` that accept `GET` requests and return a rendered HTML view (depending on the route in question).  

## Routes by Blueprint

In this sub-section, we cover the various blueprints constructed and used in PlantConnectome.  These blueprints are listed in no particular order.

### `term_searches.py`

The module `term_searches.py` contains five different routes for various search options in the first form (i.e., searching for entities) of the application.  A constant `DATABASE` has also been defined in this module - an un-serialized file `allDic2` that contains all entities in the database.  

The utility function `generate_search_route` is a function factory that - given a searchable object `to_search` and a string `search_type`, returns a function meant to be used as a route handler.  As the search routes are virtually identical to one another, a function factory keeps the code as DRY as possible.  Nonetheless, a total of five functions have been defined - each to handle a different search case:

```python
normal = generate_search_route(DATABASE, 'default')
exact = generate_search_route(DATABASE, 'exact')
alias = generate_search_route(DATABASE, 'alias')
substring = generate_search_route(DATABASE, 'substring')
non_alpha = generate_search_route(DATABASE, 'non-alphanumeric')
```

The above functions were then registered as route handlers to the blueprint via the method `.add_url_rule()`.

### `author_search.py`

This Python module contains the route to allow users to search for entities using an author's name.  

### `title_searches.py`

This Python module contains the route to allow users to search for entities based on a Pubmed ID.