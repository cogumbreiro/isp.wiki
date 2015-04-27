Given that the code in [TransitionList.cpp:96] performs a shallow copy of `_tlist[index]` into `t`:
```c++
_tlist[index].GetEnvelope()->issue_id = -1;
t->unref();
t->t = _tlist[index].t;
```
Why is the first line above required? Why do we need to set `issue_id` to `-1`?

[TransitionList.cpp:96]: https://github.com/cogumbreiro/isp/blob/master/scheduler/TransitionList.cpp#L96