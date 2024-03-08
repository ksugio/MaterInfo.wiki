# Windowsでの開発環境の構築

Python（64ビット版）のファイルを[サイト](https://www.python.org/downloads/windows/)からダウンロードしてインストール

コマンドプロンプトから仮想環境を作成して，仮想環境へ移行
```
python -m venv venv
cd venv
Scripts\activate.bat
```
仮想環境へ必要なライブラリをインストール
```
(venv) pip install wheel
(venv) pip install Django==4.2
(venv) pip install MPLn23d
(venv) pip install MPImfp
(venv) pip install django-bootstrap5
(venv) pip install opencv-python
(venv) pip install pillow
(venv) pip install pandas
(venv) pip install matplotlib
(venv) pip install seaborn
(venv) pip install scikit-learn
(venv) pip install djangorestframework
(venv) pip install markdown
(venv) pip install django-filter
(venv) pip install djangorestframework-simplejwt
(venv) pip install djoser
(venv) pip install ldap3
(venv) pip install django-mdeditor
(venv) pip install diff-match-patch
(venv) pip install django_cleanup
(venv) pip install pybeads
(venv) pip install lmfit
(venv) pip install GitPython
(venv) pip install xgboost
(venv) pip install lightgbm
(venv) pip install optuna
(venv) pip install umap-learn
(venv) pip install skl2onnx
(venv) pip install onnxmltools
(venv) pip install onnxruntime
(venv) pip install shap
(venv) pip install django-environ
```
ソースコードを [https://github.com/ksugio/MaterInfo](https://github.com/ksugio/MaterInfo)
からダウンロードして venv フォルダーに展開する。 Git を使う場合のコマンドは以下の通り。
```
git clone https://github.com/ksugio/MaterInfo.git
```
マイグレーションファイルを新規作成する場合はすべてのアプリケーションに対して makemigrations を実行する。
また，migrate の後，管理ユーザーを作成する。
```
(venv) cd MaterInfo
(venv) python manage.py makemigrations accounts album article calendars collect \
 comment density document general hardness image material plot poll project \
 public reference repository sample schedule value
(venv) python manage.py migrate
(venv) python manage.py createsuperuser
```
マイグレーションファイルが既に存在する場合は makemigrations および migrate を実行する。
```
(venv) cd MaterInfo
(venv) python manage.py makemigrations
(venv) python manage.py migrate
```
サーバーを立ち上げて
```
(venv) python manage.py runserver
```
[http://127.0.0.1:8000/](http://127.0.0.1:8000/)にブラウザでアクセスしてトップページが表示されればインストールは成功

# Dockerイメージの作成

「Windowsでの開発環境の構築」においてマイグレーションファイルが作成されていることを前提とする。

Docker Desktop for Windowsを[サイト](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe)からダウンロードしてインストール

compose.yaml の materinfo セクションの "image" を "build" に変更する。
```
    #image: ksugio/materinfo:latest
    build: .
```
compose.yaml の nginx セクションの "image" を "build" に変更する。
```
    #image: ksugio/materinfo-nginx:latest
    build: ./nginx
```
コマンドプロンプトを立ち上げ， ルートフォルダに移動してコンテナを作成・起動する。
```
docker compose up -d
```
コンテナの作成・起動が成功したら，materinfoのシェルを立ち上げる。
```
docker compose exec materinfo /bin/bash
```
マイグレート，管理ユーザー作成，静的ファイル収集を実行する。
```
(materinfo) python manage.py migrate
(materinfo) python manage.py createsuperuser
(materinfo) python manage.py collectstatic
```
Dockerコンテナを再起動して
[http://localhost:8080/](http://localhost:8080/) にアクセスするとログイン画面が現れるので，作成した管理ユーザーでログインする。
