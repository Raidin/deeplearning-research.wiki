* Install Virutalenv
  * $ pip install virtualenv
* python version별 가상환경 생성
```sh
# python2
$ python -m virtualenv venv
$ virtualenv venv --python=python
$ virtualenv venv --python=python2.7

# python3
$ python3 -m virtualenv venv
$ virtualenv venv --python=python3
$ virtualenv venv --python=python3.7
```
* python version별 가상환경 실행/종료
  * 실행 → $ source [venv]/bin/activate
  * 종료 → $ deactivate

