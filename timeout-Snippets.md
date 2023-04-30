# Timeouts
Timeouts can be useful if there's an operation you think might hang up your program and you don't want it to. They interrupt the normal watchdog timer temporarily for the purpose of ensuring a given task doesn't take longer than a certain amount of time.


 > **It is recommended that you understand Python classes and methods reasonably well before using this feature.**
 >
 > This module should not be required to produce a working cube, but might come in handy if you decide to use this functionality.
 >
 > Regardless, it is present under the hood of the `irrx` module, in case you're curious.

ServerCom's timeout module comes from this Gist by Joseph R. Freeston: <https://gist.github.com/snorklerjoe/1b6ffe4b4c46bed7bf34dd03a431c1bc>

# Usage Example:

Simple, returning `None` on timeout:
```Python
import time
from servercom import timeout

@timeout.Timeout(5)      # Timeout of 5 seconds
def test(num):
    """Function will count up to (exclusive) the number given as an argument,
    waiting one second between each integer and returning the string of each
    integer concatenated.
    """
    a=''
    for i in range(num):
        time.sleep(1)
        a += str(i)
    return a

print("Will work:")
print(test(3))           # prints "012"
print()
print("Will not work:")
print(test(8))           # prints None
print()
```


More complex, with timeout exception handling:
```Python
import time
from servercom import timeout

@timeout.Timeout(5, timeout.TimeoutBehavior.RAISE)      # Timeout of 5 seconds
def test(num):
    """Function will count up to (exclusive) the number given as an argument,
    waiting one second between each integer and returning the string of each
    integer concatenated.
    """
    a=''
    for i in range(num):
        time.sleep(1)
        a += str(i)
    return a

try:
    test(12)
    print("This will never be printed!")
    print("test(12) will time out before it ever gets the chance to finish!")
except timeout.WatchDogTimeout:
    print("Oooh, it timed out!")
    # Presumably do something more interesting...
    # We bothered to catch the timeout, after all!

```
