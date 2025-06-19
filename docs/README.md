# ModelingHub docs


This folder includes source code for building the docs. Users are unlikely to need to do this themselves. Instead, view the ModelingHub docs at http://docs.idmod.org/projects/modelinghub. 

To build the docs, follow these steps:

1. Install mkdocs and associated packages:
    ```
    pip install -r docs/requirements.txt
    ```

2.  Build the documents with `mkdocs build`.

    Alternatively, you can preview the docs in a browser window as you make changes using
    `mkdocs serve`. 

3.  The built documents will be in `./_build`.