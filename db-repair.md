# Web-based Database Repair Tool

The database repair tool can be used as long as you are able to still log in.

URL formation:
```
https://whsproject.club/admin/db-repair/<broken|all|safe>/<User|Team|BeaconMessage|DataPoint|...>/{}
```
The query can be something other than `{}` also- this is a json-formatted MongoDb query.

--------------------------------------------------------------------------

# Emergency Python Shell Instructions

While the containers are running, run the following in a terminal:
```bash
docker exec -it $(docker container ls | grep app | sed 's/\s.*$//') python3
```
This will drop you to a live Python console in the web app's container.

Connect to the database by running:
```python
from cubeserver_common import configure_db
configure_db()
```

Make the database modifications necessary- _Don't forget to save!!!_

Hit `CTRL-D` when finished.
