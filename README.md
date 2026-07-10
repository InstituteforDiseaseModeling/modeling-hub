# ModelingHub docs

The ModelingHub is a tool-agnostic set of documentation aimed at presenting the fundamentals around disease modeling, different types of models, and calibration approaches and examples. The material provides a roadmap for learning and relies heavily on links to other educational resources and examples both inside and outside of IDM. The goal is to provide readers with information necessary to select and use the most appropriate model and calibration approach for a given research question and context.

The built site is currently hosted at [docs.idmod.org/modeling-hub/](https://docs.idmod.org/modeling-hub/).

## Doc builds and previews

The docs/ folder includes source code for building the docs. You should build or preview the documentation locally before submitting documentation changes. This folder also includes GH-Actions for running a test doc build when PRs are opened and pushing changes to GH-Pages when PRs are merged.

### Install required packages

1. Install MkDocs and associated packages:
    ```
    pip install -r docs/requirements.txt
    ```
### Build the docs

1.  Build the documents:
    ```
    mkdocs build
    ```
2.  The built documents will be in `site/`.

### Preview the docs in a browser

1. Run a local server with:
   ```
   mkdocs serve --watch .
   ```

    The `watch` option will rebuild on changes outside the docs/ folder, such as docstring changes.

2. Open a browser window at http://127.0.0.1:8000/modeling-hub.
