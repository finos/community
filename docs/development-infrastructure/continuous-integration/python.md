---
id: python
title: Python
description: "Python CI for FINOS: pip, poetry, tox, and GitHub Actions to test and package data and service projects with consistent quality in open finance."
---

[**Python**](https://www.python.org/) is an interpreted, object-oriented, high-level programming language with dynamic semantics.  Packages are published on the [Python Package Index (PyPI)](https://pypi.org/).

## Publishing on PyPI
Python packages can be easily installed using [pip](https://pip.pypa.io/). To publish a package from GitHub Actions, use PyPI [Trusted Publishing](https://docs.pypi.org/trusted-publishers/): PyPI accepts a short-lived OpenID Connect (OIDC) token from the workflow, so no PyPI API token needs to be stored as a secret.

To set it up:
1. Email [help@finos.org](mailto:help@finos.org) to add the [trusted publisher](https://docs.pypi.org/trusted-publishers/adding-a-publisher/). FINOS owns the PyPI accounts for FINOS projects, so FINOS sets it up. Include the PyPI project name, the GitHub repository (for example `finos/<repository>`), the workflow file name and, if you use one, the GitHub environment name (for example `pypi`).
2. Build the distributions (for example with `python -m build`) in an earlier job or step.
3. Upload them with [`pypa/gh-action-pypi-publish`](https://github.com/pypa/gh-action-pypi-publish), in a job that has `permissions: id-token: write`.

With Trusted Publishing, `pypa/gh-action-pypi-publish` also generates and uploads signed [digital attestations](https://peps.python.org/pep-0740/) for each distribution file by default.

For example, [morphir-python](https://github.com/finos/morphir-python/blob/main/.github/workflows/release.yml#L264-L291) publishes from a job that runs in a `pypi` environment:

```yml
  publish:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      id-token: write # PyPI Trusted Publishing (OIDC)
    environment:
      name: pypi
      url: https://pypi.org/project/<your-project>/
    steps:
      - name: Download the distributions
        uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: dist
          path: dist/

      - name: Publish to PyPI
        uses: pypa/gh-action-pypi-publish@7245906fb61fa33a13554f9d5fb856fe61758086 # v1.14.3
```

## Links
- [PEP 8](https://peps.python.org/pep-0008/), the style guide for Python code
- [Python Packaging User Guide](https://packaging.python.org/), including how to [publish with GitHub Actions](https://packaging.python.org/en/latest/guides/publishing-package-distribution-releases-using-github-actions-ci-cd-workflows/)
- [Python semantic release](https://python-semantic-release.readthedocs.io/), automatic semantic versioning for python projects
