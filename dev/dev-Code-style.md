# Code Style Guidelines
Expectations on code style within the contribution team. Use these guidelines to influence and use your best judgement when choosing to adhere to them or differ from them.

## Linting
We recommend using a linter before committing. The linter will check that the code adheres to our style guidelines and
will warn a developer before committing or prevent them from committing depending on preference. We are currently investigating
how to best implement this.

The CI server will run linting on all pushes to remote. This will ensure that linting is performed before branches are allowed to be merged into Main.

## Automated Corrections
The linter will detect poorly formatted code. Some of this can be fixed with an automated correction tool such as 
Black (Python) or Prettier (JavaScript). It is the developer's choice whether to use these tools and whether to use them as a manual step or a pre-commit hook. 

### Code style guidelines
For consistency, in all languages, please use spaces for indentation. Your IDE should convert tabs to the appropriate number of spaces
#### Python
We use [PEP8](https://www.python.org/dev/peps/pep-0008/) as the base for our style guidelines. Particular changes include:

* Being consistent with string formatting techniques. In this project we use f strings to input variables into strings, for example: 
```python
name = "Luke"
greeting = f"Hi, my name is {name}"
```
* Ordering imports. Imports should be ordered into 3 groups in this order
    1. Python standard library modules e.g. `os`, `math`
    2. External dependencies e.g. `PIL`, `Flask`, `numpy`
    3. Internal imports, modules within this repository.

* Importing local modules. In this repository we recommend importing modules with relative path e.g. 
```python
from ..formatterrs import LongDateFormatter
```

We use Flake8 to provide linting with automated corrections done by Black.

#### JavaScript
We use ESLint to lint our project with the configuration file and rules set in the repository.

One of the particular rule changes from the default for this project is 2 spaces of indentation rather than 4.