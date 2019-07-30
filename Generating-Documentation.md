# Documentation

This repository hosts two websites

1. main [Jupinx](https://github.com/QuantEcon/jupinx) landing page through Github Pages in `docs`
1. [readthedocs](https://jupinx.readthedocs.io/en/latest/?badge=latest) documentation in `docs/sphinx`

both are built as a service through github pages and readthedocs services. However if you want to view them locally you can.

## Building `Jupinx` Landing Page Locally

1. Install [Jekyll](https://jekyllrb.com/docs/installation/)
1. Run `jekyll build` in `docs` directory

that will generate a static site in `docs/_site`

## Building `redthedocs` pages locally

1. Run `make html` in `docs/sphinx`

this will generate a static site in `docs/sphinx/_build`
