# サーバーの移動
移行元でデータベースのバックアップ
```
(venv) python manage.py dumpdata --exclude contenttypes > dump.json
```
メディアファイルとリポジトリのバックアップ
```
tar cvfz media.tgz media
tar cvfz repos.tgz repos
```
移行先でマイグレート後にリストア
```
(venv) python manage.py migrate
(venv) python manage.py loaddata dump.json
```
移行先でメディアファイルとリポジトリを展開する
```
tar xvfz media.tgz
tar xvfz repos.tgz
```