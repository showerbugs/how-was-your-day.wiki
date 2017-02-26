# Backend

Backend의 기본적인 사용 기술은 다음과 같다.

- Python3
- Flask
- SQLAlchemy (+ Alembic)
- PostgreSQL

## Python

다음을 참고하여 Python 개발을 위한 기본적인 환경을 설정한다.

- [Pyenv, Virtualenv, Autoenv로 Python 환경 설정하기](https://qodot.github.io/Pyenv-Virtualenv-Autoenv%EB%A1%9C-Python-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0.html)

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

Flask를 실행하기 위해서는 아래 과정을 통해 Flask 인스턴스를 생성한 모듈을 지정해야 한다.

```sh
export FLASK_APP=wsgi.py
```

Flask App 실행

```sh
flask run
```

## SQLAlchemy, Alembic

다음 링크를 참조하여 SQLAlchemy와 Alembic의 개발 환경을 설정하고 간단한 사용법을 익힐 수 있다.

- [SQLAlchemy Quickstart](https://qodot.github.io/SQLAlchemy-Quickstart.html)
- [Alembic Quickstart](https://qodot.github.io/Alembic-Quickstart.html)

## PostgreSQL

PostgreSQL의 데몬을 실행시키려면 다음과 같이 입력한다. (OS X 기준)

```sh
postgres -D /usr/local/var/postgres
```

`howwasyourday`에 쓰이는 postgres databse를 생성한다. 여기서는 *howwasyourday* 와 *howwasyourday_test* 를 생성한다.(기본값)

```sh
createdb howwasyourday
createdb howwasyourday_test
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
npm install (자동으로 노드 최신 안정화 버전 설치 current: 6.9.1)
```

## 개발환경 세팅
```sh
cd client && npm install
npm start
```

후에 localhost:8080으로 접속
