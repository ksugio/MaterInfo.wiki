# Ubuntu22.04LTSへのデプロイ

Python3およびgitはインストール済み。
nginxおよびmariaDBをインストールする。
```
sudo apt update
sudo apt upgrade
sudo apt install nginx
sudo apt install mariadb-server
sudo apt install default-libmysqlclient-dev
```
仮想環境を作成して，仮想環境へ移行
```
python3 -m venv venv
cd venv
source bin/activate
```
仮想環境へ必要ライブラリをインストール
```
(venv) pip install --upgrade pip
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
(venv) pip install mysqlclient==2.1.0
(venv) pip install uwsgi
```
ソースコードをダウンロードする
```
git clone https://github.com/ksugio/MaterInfo.git
```
データベースの作成
```
sudo mysql -u root
mysql> create user 'materinfouser'@'localhost' identified by 'materinfopw';
mysql> create database materinfo;
mysql> grant all privileges on materinfo.* to 'materinfouser'@'localhost';
mysql> flush privileges;
```
データベース名 materinfo，ユーザー名 materinfouser および パスワード materinfopw は適当に変更してください。
MariaDB を使用するので，settings.py の DATABASES の sqlite3 の設定をコメントアウトして，mysql の設定を有効にする。
データベース名，ユーザー名およびパスワードは先ほど登録したものを設定する。
```
DATABASES = {
    #'default': {
    #    'ENGINE': 'django.db.backends.sqlite3',
    #    'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    #}
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'materinfo',
        'USER': 'materinfouser',
        'PASSWORD': 'materinfopw',
        'HOST': 'localhost',
        'PORT': '3306',
        'OPTIONS': {
            'init_command': "SET sql_mode='STRICT_TRANS_TABLES'"
        }
    }
}
```
SECRET_KEYを適当な値に変更し， DEBUG を Falseに設定する。
```
SECRET_KEY = 'v7u0e4hc403+rzi213ylbd5r@_oyrt-vtkf1aqpc9t=w-)0tkn'
DEBUG = False
```
データの保存先を /home/ubuntu/data に変更する場合は以下のように記述する。
```
#DATA_DIR = BASE_DIR
DATA_DIR = '/home/ubuntu/data'
```
また，NginxのX-Accel-Redirectを利用するために以下のように設定する。
```
#MEDIA_ACCEL_REDIRECT = False
MEDIA_ACCEL_REDIRECT = True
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
uwsgi.ini の chdir を MaterInfo のインストールディレクトリに変更する。
MaterInfo が /home/ubuntu/venv/MaterInfo にインストールされている場合，以下のように変更する。
```
[uwsgi]
chdir = /home/ubuntu/venv/MaterInfo
module = config.wsgi:application
http = :8000
processes = 4
```
uwsgi サーバーを立ち上げ，ブラウザで localhost:8000 にアクセスしてログイン画面が現れれば，第一段階は成功。
```
(venv) uwsgi --ini uwsgi.ini
```
次に，/etc/nginx/sites-available/default を以下のように変更する。
```
server {
    listen 80;
    server_name 192.168.1.10;

    client_max_body_size 50m;

    location /static {
        alias /home/ubuntu/data/static;
    }

    location /media {
        internal;
        alias /home/ubuntu/data/media;
    }

    location / {
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass http://localhost:8000;
        include /home/ubuntu/venv/MaterInfo/uwsgi_params;
    }
}
```
Nginx を再起動する。
```
sudo systemctl restart nginx
```
サービスを自動起動するために /etc/systemd/system に以下の内容でファイル（uwsgi.service）を追加する。
```
[Unit]
Description=uWSGI service for MaterInfo

[Service]
ExecStart=/bin/bash -c 'source /home/ubuntu/venv/bin/activate; uwsgi --ini /home/ubuntu/venv/MaterInfo/uwsgi.ini'
ExecStop=/bin/kill -INT ${MAINPID}
Restart=no
KillSignal=SIGOUT

[Install]
WantedBy=multi-user.target
```
uwsgi(MaterInfo)を起動する。
```
sudo systemctl start uwsgi
```
ブラウザでサーバーにアクセスしてトップページが表示されればデプロイは成功， 作成した管理ユーザーでログインする。
