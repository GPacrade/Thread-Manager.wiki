# Basic
That is what we can do with thread object
* `lock()` or `pause()` it pause thread running
* `unlock()` or `continueTh()` it continue thread running
* `abort()` just abort thread running
* `getStatus()` return current thread status (none,starting,work,sleep,wait,lock,end_of_life,has_solve)
* `wait(thread_satus)` waiting for a specific thread status __*__
* `isDeath()` return true if thread end of their life or aborted
* `getID()` return thread id __**__

# Transferring result through threads

Thread object has lot functions for geting result from another thread

To understand how they work, imagine that 'thread_object_t' is actually a list of results that it receives from another thread. 

* `getResult()` lock current thread and unlock with putting result at list if thread resturn result __**__

* `tryGetResult()` same as `getResult()` but not throwing if thred died
* `getNewResult<T>()` same as `getResult()` but return result
* `takeNewResult<T>()` same as `getNewResult<>()` but not save result at list
* `takeResult<T>()` return result from list and remove it (if list empty, behavior come like `takeNewResult<T>()`)
* `clearResult()` just clear result list

__All this functions not automaticaly collect result__

__and can not catch result if async mode disabled__, for enable this use:
```cpp
tmp.subResultHandle(true);
```
Then all results will be added to list


__*__ - throw 'thread_exception' if thread get status end of life but current thread wait another status

__**__ - throw 'thread_exception' if thread end of life or aborted