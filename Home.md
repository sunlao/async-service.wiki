# Welcome to the async-service wiki!

## Mac Pre-Req

### Assumptions:
- Homebrew and associated development tools are installed

### Install
- brew install python@3.12
- brew install docker docker-buildx docker-compose kubectl kubectx
- brew install colima
- brew install postgresql

### Using Containers
- colima start --cpu 4 --memory 8 --disk 200
- colima stop
- docker ps

Fix Containers
- colima delete

## Virtual Environments 

```shell
python3.12 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-test.txt
```

## Testing

We use [pytest](https://docs.pytest.org/en/latest/getting-started.html) and [tox](https://tox.readthedocs.io/en/latest/) to facilitate local testing. Tox will also assert linting, verify code style, format code, execute code coverage reports and check for safety.

### Linting and Code Style

Linting and code style guidelines. One of the easiest ways to align on linting and code style is when a team agrees to use the same tools that are easy to configure the same way. We encourage [VS Code](https://code.visualstudio.com/) to facilitate code style, linting and pair programming.

We recommend these extensions for a consistent experience

* Code Spell Checker
* markdownlint
* Pylance
* Python
* YAML

The intent is to align [Pep8](https://www.python.org/dev/peps/pep-0008/) standards and python best practices. We can also use [MAKE](https://opensource.com/article/18/8/what-how-makefile) to manage lint execution.

use `make lint_local` to execute [pycodestyle](https://pypi.org/project/pycodestyle/), [pylint](https://pypi.org/project/pylint/) and [black](https://pypi.org/project/black/). Configurations for these files are stored in tox.

### Tests

- Tests are stored in `tests/pytest/` 
- Fixtures used to support tox tests are stored in `tests/fixtures`

[Fixtures](https://docs.pytest.org/en/latest/fixture.html) are pytest abstractions for reusable test components

### Code Coverage

[codecoverage](https://coverage.readthedocs.io/en/v4.5.x/) is used facilitate testing coverage. Each tox execution overwrites an HTML coverage report to `tests/codecoverage/index.html`.  This folder is in .gitignore. 

For code coverage exclusions We can use the comment `# pragma: no cover` to mark lines that of code that will be reported as excluded

pipeline codecoverage report is saved [HERE](https://sunlao.github.io/async-service/)

### Safety

We use 

- [Bandit](https://pypi.org/project/bandit/) for security oriented static analyser for python code
- [Safety](https://pypi.org/project/safety/) Checks installed dependencies for known vulnerabilities and licenses

We can also use [MAKE](https://opensource.com/article/18/8/what-how-makefile) to manage safety execution. 

```SHELL
make safety_local
```
