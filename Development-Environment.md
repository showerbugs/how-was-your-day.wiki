# Backend

Backend의 기본적인 사용 기술은 다음과 같습니다.

- Python3
- Flask
- SQLAlchemy (+ Alembic)
- PostgreSQL

## Python

다음을 참고하여 Python 개발을 위한 기본적인 환경을 설정한다.

[Python 환경 설정](https://github.com/qodot/wiki/wiki/Python-Pyenv-Virtualenv-Autoenv)

그리고 프로젝트를 위한 가상환경을 생성한다.

```sh
pyenv virtualenv 3.5.2 how-was-your-day
```

생성한 가상환경을 활성화한다.

```sh
pyenv activate how-was-your-day
```

이제 활성화된 가상환경에 원하는 파이썬 라이브러리를 `pip install <package_name>`으로 설치할 수 있다. 만약 프로젝트에서 이미 사용하고 있는 라이브러리를 모두 설치하려면 다음과 같이 입력한다.

```sh
pip instal -r requirements.txt
```

## Flask

Flask app 실행하기 위해서는 아래 과정을 통해 main 파일을 지정해야 한다.

```sh
export FLASK_APP=wsgi.py
```

Flask 프로젝트를 실행 방법
```sh
flask run
```

```
postgres -D /usr/local/var/postgres
```

# Frontend

## nvm 설치
```sh
$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.1/install.sh | bash
```

```sh
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
```

설치 후
```
nvm install (자동으로 노드 최신 안정화 버전 설치 current: 6.9.1)
```

## 개발환경 세팅
```sh
cd client && npm install
npm start
```

후에 localhost:8080으로 접속