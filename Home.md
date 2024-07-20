# Welcome to the async-service wiki!

## Virtual Environments 

```shell
python3.8 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-test.txt
```

## Container Development Pre-Req

Install
- brew install docker docker-buildx docker-compose kubectl kubectx
- brew install colima

Using
- colima start --cpu 4 --memory 8 --disk 200
- colima stop

Fix
- colima delete