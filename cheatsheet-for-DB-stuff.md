to dump data to a file called "db.json":

    python manage.py dumpdata --exclude auth.permission --exclude contenttypes > db.json 

To load this data:

    python manage.py loaddata db.json    

To start over with new database:
```
     $ createdb < db name >
     $ psql < db name >
     $ > CREATE EXTENSION postgis;
```
then edit settings.py file to have your database name   
and DELETE ALL MIGRATIONS FILES FROM THE MIGRATIONS FOLDER IF STARTING WITH NEW DATABASE

then make migrations:    
```
$ python manage.py makemigrations Ashbourn
$ python manage.py migrate
```    
if those don't work then try this one to sync the db:    
```
$ python manage.py migrate --run-syncdb
```
createsuperuser again:    
```
python manage.py createsuperuser
```
Check if new requirements:    
```
pip install -r requirements.txt
```
 
