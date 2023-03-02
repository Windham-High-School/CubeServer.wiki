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

Make the database modifications necessary- _Don't forget to save if necessary!!!_
Changes made using `PyMongoModel.collection` will be committed immediately with no reversibility.

Hit `CTRL-D` when finished.


## Here's an example where I had to delete the entire collection of datapoints:
``` bash
joseph@sting ~/projects/CubeServer git:(47-fix-scoring ?2 ~7)
(130) > docker exec -it $(docker container ls | grep app | sed 's/\s.*$//') python3
Python 3.10.10 (main, Mar  1 2023, 15:30:00) [GCC 10.2.1 20210110] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from cubeserver_common import configure_db
>>> configure_db()
>>> 
>>> from cubeserver_common.models.datapoint import DataPoint
>>> 
>>> all_data = DataPoint.find()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/usr/local/lib/python3.10/site-packages/cubeserver_common/models/datapoint.py", line 111, in find
    return cls.find_sorted(*args, **kwargs, key="moment", order=DESCENDING)
  File "/usr/local/lib/python3.10/site-packages/cubeserver_common/models/utils/modelutils.py", line 333, in find_sorted
    return [
  File "/usr/local/lib/python3.10/site-packages/cubeserver_common/models/utils/modelutils.py", line 334, in <listcomp>
    cls.decode(document)
  File "/usr/local/lib/python3.10/site-packages/cubeserver_common/models/utils/modelutils.py", line 263, in decode
    new_object._setattr_shady(field_name, val)
  File "/usr/local/lib/python3.10/site-packages/cubeserver_common/models/utils/modelutils.py", line 290, in _setattr_shady
    super().__setattr__(__name, __value)
AttributeError: can't set attribute 'multiplier'
>>> all_data = DataPoint.collection.find()
>>> all_data[0]
{'_id': ObjectId('63c42d6d61e2f20f268bfc27'), 'team_reference': ['None', ObjectId('63c42c99298f1886f1564057')], 'category': ['cubeserver_common.models.datapoint.DataClass', 'signal'], 'value': ['None', True], 'moment': ['None', datetime.datetime(2023, 1, 15, 16, 35, 6, 517000)], 'is_reference': ['None', False], 'rawscore': ['None', 25], 'multiplier': ['None', 1.0]}
>>> all_data = DataPoint.collection.delete_
DataPoint.collection.delete_many(  DataPoint.collection.delete_one(
>>> DataPoint.collection.delete_many({})
>>> 
```
