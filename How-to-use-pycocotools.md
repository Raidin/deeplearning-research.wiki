* pycocotools setting
  * python library 설치
  ```shell
  $ git clone https://github.com/cocodataset/cocoapi.git
  $ cd cocoapi
  $ cd PythonAPI
  $ python setup.py build_ext install --record uninstall.txt
  $ pip show pycocotools
  ```

  * python library 설치(setup.py)를 통해 설치 한 경우 삭제 방법
  ```shell
  $ cd cocoapi/PythonAPI
  $ cat uninstall.txt | xargs rm -rf
  ```

  * library 설치 없이 source level로 사용
  ```python
  import sys
  sys.path.insert(0, 'path to cocoapi')
  ```

* [MSCoCo Dataset Format](http://cocodataset.org/#format-data)


* pycocotools 사용해서 GT bbox display : [BBox Visualize](https://github.com/cocodataset/cocoapi/pull/183/commits/2e75dbf4c52c6625d7f43e513ec824e62d80719f)