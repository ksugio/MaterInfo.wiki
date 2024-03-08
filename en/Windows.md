# Building a development environment on Windows

Download and install the Python (64-bit version) file from [site](https://www.python.org/downloads/windows/)

Create a virtual environment from the command prompt and migrate to the virtual environment.
```
python -m venv venv
cd venv
Scripts\activate.bat
```
Install the necessary libraries to the virtual environment.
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
Download source code from [https://github.com/ksugio/MaterInfo](https://github.com/ksugio/MaterInfo)
and extract to venv folder. If you use Git, use following command:
````
git clone https://github.com/ksugio/MaterInfo.git
````
When creating new migration files, run makemigrations for all applications.
Also, create an administrative user after migrating.
```
(venv) cd MaterInfo
(venv) python manage.py makemigrations accounts album article calendars collect \
 comment density document general hardness image material plot poll project \
 public reference repository sample schedule value
(venv) python manage.py migrate
(venv) python manage.py createsuperuser
```
Run makemigrations and migrate if migration files already exist.
```
(venv) cd MaterInfo
(venv) python manage.py makemigrations
(venv) python manage.py migrate
```
Start up the server.
````
(venv) python manage.py runserver
````
If you access [http://127.0.0.1:8000/](http://127.0.0.1:8000/) with a browser and the top page is displayed,
the installation is successful.

# Creation of Docker Image

It is assumed that the migration files have been created in "Building a development environment on Windows".

Download and install Docker Desktop for Windows from [site](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe)

Change "image" in the materinfo section of compose.yaml to "build".
````
     #image: ksugio/materinfo:latest
     build: .
````
Change "image" in the nginx section of compose.yaml to "build".
```
    #image: ksugio/materinfo-nginx:latest
    build: ./nginx
```
Launch the command prompt, move to the root folder, and create and start the Docker container.
````
docker compose up -d
````
Once the container has been successfully created and started, launch the materinfo shell.
````
docker compose exec materinfo /bin/bash
````
Perform migration, create administrative users, and collect static files.
````
(materinfo) python manage.py migrate
(materinfo) python manage.py createsuperuser
(materinfo) python manage.py collectstatic
````
Restart the Docker container.
When you access [http://localhost:8080/](http://localhost:8080/),
a login screen will appear, so log in with the administrator user you created.
