# Timing operations

_Note: Remember all times are ultimately stored as their respective [unix timestamp/epoch time](https://www.epochconverter.com/)!_


Make sure you've synced time with the server and imported the proper library as per the servercom snippets!


Show current time:
``` Python
print(timetools.Time.now())
```

Find elapsed time:
``` Python
before = timetools.Time.now()

# Do something here...

elapsed_time = timetools.Time.now() - before
print(elapsed_time)
```

Find minutes since hour:
``` Python
current_time = timetools.Time.now()
min_since_hr = int((current_time % timetools.TimeUnit.HOUR) // timetools.TimeUnit.MINUTE)
print(min_since_hr)
```
