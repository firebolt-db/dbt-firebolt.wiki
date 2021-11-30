dbt-firebolt requires linting be done before commits can be merged. This linting involves:

1. Check for merge conflicts
1. setup-cfg-fmt to check .cfg file
1. autoflake to remove unused imports
1. isort to correctly order imports
1. black
1. flake8

All of these checks can be run locally by installing 
isort>=5.10
flake8>=4.0
black>=21.10
pre-commit==2.15.0

Support for running mypy and Pydantic is coming.

Specific setting can be found in setup.cfg, but the current dbt-firebolt specs are as follows:
1. isort uses default settings
1. Flake8, per Black suggestions:
    1. Ignores E203, dealing with `:` in list slices.
    1. Ignores W503, which deals with operator alignment.
    1. Ignores F401—ignore unused imports—on `__init__.py` files.
    1. Sets line length = 88.
1. Black: prefer single quotes
