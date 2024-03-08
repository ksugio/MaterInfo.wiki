# Move server
Back up the database at the source.
```
(venv) python manage.py dumpdata --exclude contenttypes > dump.json
```
Back up media files and repositories.
````
tar cvfz media.tgz media
tar cvfz repos.tgz repos
````
Restore at the destination
````
(venv) python manage.py migrate
(venv) python manage.py loaddata dump.json
````
Restore media files and repositories at the destination
````
tar xvfz media.tgz
tar xvfz repos.tgz
````
