# Available key-codes

The module supports all keyboard letters, capital letters (passed as `A`, not `shift+a`), numbers (doesn't differentiate between alpha and numpad) and special characters, along with the following special keys/combinations:
| keyboard key | name |
| :---: | :---: |
| space | `space` |
| enter/return | `enter` |
| tabulator | `tab` |
| escape | `escape` |
| backspace | `backspace` |
| up arrow | `up` |
| down arrow | `down` |
| left arrow | `left` |
| right arrow | `right` |
| delete | `delete` |
| insert | `insert` |
| home | `home` |
| end | `end` |
| page up | `pageup` |
| page down | `pagedown` |
| f1 - f10 | `f1` - `f10` |
| control-a - control-z\* | `ctrl+a` - `ctrl+z` |

\**control-i, control-j and control-m are not available due to representing tab, enter and newline*

# Checking functions

## HasKeypress
```python
Input.HasKeypress()
```
checks if there has been a keypress which was not yet processed

## GetKeypress
```python
key = Input.GetKeypress()
```
returns the next keypress in the buffer 
* `key`: the name of the key that was pressed

> **WARNING** - this is a blocking call; if used without checking `Input.HasKeypress`, the program will stop and wait until the user presses a key