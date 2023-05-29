# Routing in PlantConnectome

As PlantConnectome is a Flask application at heart, all route handlers are essentially functions.  PlantConnectome's routes are defined using a decorator or the `.add_url_rule()` method.

Nonetheless, it may still be beneficial to understand the design principles behind PlantConnectome's routes lest routes are introduced in the future.

## Overview

Routing in PlantConnectome is divided up into 
 