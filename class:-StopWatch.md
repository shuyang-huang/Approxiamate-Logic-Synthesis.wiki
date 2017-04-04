## `class StopWatch`
***
Interface & implementation: `common/stopwatch.h`

Implements a very easy to use high resolution stopwatch. 

Usage:
* include `#include <common.h>`
* Construction: `StopWatch (std::string name)`. **Optional** argument `name` to intantiate the object. The name is optional. It will appearing in printed ouputs.
* Begin timing `void StopWatch::start()`. 
* Take a time `long StopWatch.take(std::string str)`. **Optional** argument `str` to name this time point. Returns number of milliseconds passed since the construction or most recent call to `start()`.
* Report the time taken down `void report(bool seconds)`. **Optional** argument `seconds` instructs the object to report in number of seconds. Default is number of milliseconds.

Example: If the object is used as (ommit some code):
```c++
StopWatch s("My Watch");
s.start();
s.take("Load");
s.take();
s.take("Gate");
s.take("Prof");
s.take("Count");
s.report();
```
The output will be 
```
Report of My Watch
                     Int      Acc
 1.           Load       2ms       2ms
 2.             T2       0ms       3ms
 3.           Gate       0ms       3ms
 4.           Prof    3191ms    3194ms
 5.          Count       0ms    3194ms
```
`Int` Means interval, time between consecutive calls to `take()`, `Acc` means accumulated time (between the call to `take()` and call to `start()`).