A base class for all screens/scenes in the program. Every class representing a different screen has to inherit from this class.

# Callbacks

These are callbacks to be overridden by your custom state class. _**Make sure to always include all the compulsory parameters**_ in your custom callback, otherwise a `TypeError` will be raised, as these parameters are always passed by the program.

## Enter
```python
state.Enter(self, prev, *args, **kwargs)
```
triggered when the state is turned active with `program.SwitchState()`
* `prev`: the previous active state of the program (will be `None` when the program has just started)
* `*args`, `**kwargs`: the optional arguments passed to the `SwitchState` call

## Update
```python
state.Update(self, dt)
```
called continually in the smallest intervals possible
* `dt`: the time since the last `Update` call ([perf_counter](https://docs.python.org/3/library/time.html#time.perf_counter) is used as the timer function)

## Keypress
```python
state.Keypress(self, key)
```
triggered when a key is pressed while this state is active
* `key`: the name of the key that was pressed

## Exit
```python
state.Exit(self, next)
```
called when this state is made inactive due to a `SwitchState` call
* `next`: the next active state (will be `None` when exiting the program)