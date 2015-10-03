# Installation Instructions


0. Make sure you have all the requirements installed.
1. Grab the code and place it in some directory (D'oh!).
2. Create a database.
3. Edit settings.py to suit your needs (mostly db configuration)
4. Generate the tables with

	```
	$ python manage.py syncdb 
	$ python manage.py migrate
	```

5. Install the [Nasal script](Nasal/)

There is a neat script in `fgserver/tools/airport_importer.py` that imports ALL the airports, whith runway and comm information, into the database from FlightGear's apt-dat.gz (or any X-Plane v810 airport file)