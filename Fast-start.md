# Fast start
``
First need create thread, for this use function
`tmgr::create_thread(function or lambda)`
 or
`tmgr::create_t_thread(function or lambda)`
 if you need locked thread when created
    __Note__
    __For work commands at below with thread object__
    __Required using another thread any functions form namespace__ `tmgr::this_thread`
    __Im recomend use__ `tmgr::this_thread::wanna_execute()` __for check all changes with context__

This function return 'context' of thread,
use it for get thread object that can manage created thread

```cpp
tmgr::thread_context_t& thread = tmgr::create_thread([](){});
tmgr::thread_object_t tmp(thread);
```
^

|  The simplest example for using it

|  `[](){}` -> lambda
