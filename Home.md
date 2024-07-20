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