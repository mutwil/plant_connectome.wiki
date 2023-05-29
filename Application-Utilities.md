# Utility Functions in PlantConnectome

All utility functions that are needed by views for certain functionalities are left in the `utils` folder in the application's root directory.  Each Python script file in the said folder is an importable Python module.  As of the time of writing, there are currently three modules:

1.  `cytoscape.py`

    This module contains helper functions that pertain to the CytoscapeJS graph that is shown on each results page.

1.  `search.py`

    This module contains helper utilities that pertain to the entity search functionality of the application (i.e., the first form of the application's index page).

1.  `text.py`

    This module contains helper functions that are responsible for generating the text summary of the CytoscapeJS graph shown.