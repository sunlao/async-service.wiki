# Welcome to the async-service wiki!

## Mac Pre-Req

Assumptions:
- Homebrew and associated development tools are installed

Install
- brew install python@3.9
- brew install docker docker-buildx docker-compose kubectl kubectx
- brew install colima
- brew install postgresql

Using Containers
- colima start --cpu 4 --memory 8 --disk 200
- colima stop
- docker ps

Fix Containers
- colima delete

## Virtual Environments 

```shell
python3.9 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-test.txt
```

## Linting and Code Style

Linting and code style guidelines. One of the easiest ways to align on linting and code style is when a team agrees to use the same tools that are easy to configure the same way. We encourage [VS Code](https://code.visualstudio.com/) to facilitate code style, linting and pair programming.

We recommend these extensions for a consistent experience

* Code Spell Checker
* markdownlint
* Pylance
* Python
* YAML

The intent is to align [Pep8](https://www.python.org/dev/peps/pep-0008/) standards and python best practices. We want standards that can be enforced in a CICD pipeline. We use [MAKE](https://opensource.com/article/18/8/what-how-makefile) to manage lint execution.

use `make lint` as part of the CICD pipeline too execute [pycodestyle](https://pypi.org/project/pycodestyle/), [pylint](https://pypi.org/project/pylint/) and [black](https://pypi.org/project/black/). Configurations for these files are stored in tox. Tox can also be used for local development as well.

## Testing

We use [pytest](https://docs.pytest.org/en/latest/getting-started.html) and [tox](https://tox.readthedocs.io/en/latest/) to facilitate local testing. Tox will assert linting, verify code style and executing code coverage reports. Tests are stored in a `tests/` folder. [Fixtures](https://docs.pytest.org/en/latest/fixture.html) are pytest abstractions for a particular type of reusable test code. Fixtures used to support tox tests are stored in `tests/fixtures`.

### Execution

* Execute the command `tox` from root of the repo directory to assert all tests.
* Execute the command `tox tests/tox_tests/test_med*` from root of the repo directory to assert just medium tests.
* Execute the command `tox tests/tox_tests/test_lrg*` from root of the repo directory to assert just large tests.
* Execute the command `tox tests/tox_tests/[file name]` from root of the repo directory to assert just a single test

### Code Coverage

This repo uses [codecoverage](https://coverage.readthedocs.io/en/v4.5.x/) to facilitate testing coverage. One Hundred percent code coverage is expected. Each tox execution currently overwrites an HTML coverage report to `tests/codecoverage/index.html`

### Code Coverage Report Exclusions We can use the comment `# pragma: no cover` to mark lines that of code that will be reported as excluded