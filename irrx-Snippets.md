Example
```Python
from servercom import irrx

message = irrx.receive()  # Times out after 10 seconds by default
# message = irrx.receive(timeout=20)  # Times out after 20 seconds; specified manually

if message:
    print(message.division)
    print(message.text)
else: # or "if message is None:"
    print("Timed out.")
```
