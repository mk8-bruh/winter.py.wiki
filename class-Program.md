The class for running and managing your custom `ProgramState`s.

# Creating a program

Create a new `Program` instance with the constructor
```python
program = Program(width, height, name = None, killKey = "escape")
```
* `width`: the width of the "window"
* `height`: the height of the "window"
* `name`: the title, displayed in the center of the top border (default: `None`)
* `killKey`: a key which automatically terminates the program (default: `"escape"`)

* `program`: the resultant `Program` instance

# Properties

## Window

### width
```python
program.width: int
```
the width of the contents of the "window" (excluding the frame)

### height
```python
program.height: int
```
the height of the contents of the "window" (excluding the frame)

### name
```python
program.name: string|None
```
the title of the "window", displayed top-center

### killKey
```python
program.killKey: string|None
```
the keypress to exit the program

## Internal

These are used internally or for debugging. **Do not overwrite these values manually**.

### currentState
```python
program.currentState: ProgramState
```
the currently active `ProgramState` instance

### exit
```python
program.exit: bool
```
whether the program shout exit upon finishing the next update

### deltaTime
```python
program.deltaTime: float
```
the time between the last two `Update`s (passed as `dt` into `ProgramState.Update`)

# Functions

## Run
```python
program.Run(state, *args, **kwargs)
```
start the program with a given state
* `state`: the first active `ProgramState`
* `*args`, `**kwargs`: optional arguments to pass to `state.Enter`

## SwitchState
```python
program.SwitchState(state, *args **kwargs)
```
deactivate the current state and set `state` as the new active state
* `state`: the new active state
* `*args`, `**kwargs`: optional arguments for `state.Enter`

## Clear
```python
program.Clear()
```
clear the contents of the "window" and redraw it

## Exit
```python
program.Exit()
```
finish the current `Update` cycle and terminate the program