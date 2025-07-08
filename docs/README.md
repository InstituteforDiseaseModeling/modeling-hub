# ModelingHub docs

The ModelingHub is a tool-agnostic set of documentation aimed at presenting the fundamentals around disease modeling, different types of models, and calibration approaches and examples. The material provides a roadmap for learning and relies heavily on links to other educational resources and examples both inside and outside of IDM. The goal is to provide readers with information necessary to select and use the most appropriate model and calibration approach for a given research question and context. 

The built site is currently hosted at https://institutefordiseasemodeling.github.io/modeling-hub/.

## Local builds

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