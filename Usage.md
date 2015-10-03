# Usage

1. Run the Django app: `$ python manage.py runserver`
2. Point to your host, port 8000 (i.e.: <http://localhost:8000>) and do some admin stuff like:
  * Create airports and runways
  * Create AI Aircrafts.
3. Run the server: `$ python server.py`
4. Start Flightgear and use the server address as a multiplayer server. The default port is 5100. Tune the radio to some controller's frequency.
  Now you can use the menu with the key `'` and communicate with the ATC controllers.
5. Access the interactive map in `/map/` (i.e.: <http://localhost:8000/map/>). 
  With no other parameters, it will show the SABE airport area (Buenos Aires, Argentina). 
  You can use the `icao` parameter to customize the startup location of the map. (i.e.: <http://localhost:8000/map/?icao=KSFO>) 
