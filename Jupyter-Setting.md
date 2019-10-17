* Install Jupyter
```sh
$ pip install jupyter
```


* Config Setting
  * Default config 파일 생성
  ```sh
  # /home/[user name]/.jupyter/ 하위에 default config(jupyter_notebook_config.py) 파일 생성됨
  $ jupyter notebook --generate-config
  ```

  * Config 수정
  ```sh
  $ cd ~/.jupyter
  $ vi jupyter_notebook_config.py

  $ ipython                                                                                                                                   
  In [1]: from IPython.lib import passwd
  In [2]: passwd()
  Enter password: 
  Verify password: 
  Out[2]: '[password key]'
  In [3]: ^D  #(^D를 입력하여 종료)                                                                                                              
  Do you really want to exit ([y]/n)? y
  
  ######################### modify #########################
  # default ip : 0.0.0.0
  # localhost만 접속 가능 : 127.0.0.1
  c.NotebookApp.ip = ‘0.0.0.0’

  # 접속 port 수정
  c.NotebookApp.port = 8888

  # 초기 실행 위치
  c.NotebookApp.notebook_dir = ‘[directory path]’

  # 최초 실행시 browser에 open 유무
  c.NotebookApp.open_browser = False

  # passward설정
  c.NotebookApp.password = '[input password key]'
  ##########################################################
  ```

* Background 실행 방법
  * 실행 명령어 뒤에 "&" 붙이기
  ```sh
  # 실행한 terminal종료시 jupyter notebook도 함께 종료 됨
  $ jupyter notebook &
  ```

  * nohup 명령어 사용
  ```sh
  # 기본 사용 법
  # terminal 종료시에도 프로그램 종료 안됨
  $ nohup jupyter notebook &
  # "nohup.out" 파일이 생성되며 출력 저장

  # 강제 종료 방법
  $ ps aux | grep jupyter
  $ kill -i [PID]

  # nohup.out 파일 생성 안하고 실행하는 방법
  $ nohup jupyter notebook >/dev/null 2>&1 &
  ```
* build kernel 추가방법
```sh
$ sudo apt-get install ipykernel
$ python -m ipykernel install --user --name [virtual env name] --display-name “[Display name on jupyter]”
```

 