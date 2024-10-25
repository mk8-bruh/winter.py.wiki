# Print calls and the buffer

## Print
```python
Terminal.Print(s, end = "")
```
print the text into the screen buffer
* `s`: the text to print
* `end`: the suffix, used for automatically inserting spaces or newlines (default: `""`)

## EmptyBuffer
```python
Terminal.EmptyBuffer()
```
clear the screen buffer

## Flush
```python
Terminal.Flush()
```
print the buffer onto the screen

# General escape sequences

## Escape
```python
Terminal.Escape(s, inst = False, gen = False)
```
generate an escape sequence with a given code/parameters (for more insight check out the [wipedia page on ANSI escape codes](https://en.wikipedia.org/wiki/ANSI_escape_code), for a comprehensive list check out [this cheatsheet](https://gist.github.com/fnky/458719343aabd01cfb17a3a4f7296797))
* `s`: the escape code
* `inst`: whether to execute the command instantaneously or add it to the buffer (default: `False`)
* `gen`: whether to print the command or generate a string and return it (default: `False`)

> *The* `inst` *and* `gen` *parameters apply for all the rest of the functions below*

## Clear
```python
Terminal.Clear()
```
clear the contents of the screen (**not the buffer**)

## SaveScreen
```python
Terminal.SaveScreen()
```
save the current screen contents internally

## LoadScreen
```python
Terminal.LoadScreen()
```
load the saved screen contents back

# Cursor control

## GetCursorPosition
```python
(x, y) = Terminal.GetCursorPosition()
```
reports the current cursor position (starting in the top-left corner)
* `x`: column (from left to right)
* `y`: row (from top to bottom)

## HomeCursor
```python
Terminal.HomeCursor()
```
move cursor to `(0, 0)`

## SetCursorPosition
```python
Terminal.SetCursorPosition(x, y)
```
move the cursor to `(x, y)`

## SaveCursorPosition
```python
Terminal.SaveCursorPosition()
```
save the cursor position internally

## LoadCursorPosition
```python
Terminal.LoadCursorPosition()
```
loads the saved cursor position

## HideCursor
```python
Terminal.HideCursor()
```
make the cursor invisible

## ShowCursor
```python
Terminal.ShowCursor()
```
re-enable cursor visibility

# Styling and colors

## Available colors

* `black`
* `red`
* `green`
* `yellow`
* `blue`
* `magenta`
* `cyan`
* `white`
* `default`

(again, the appearance might vary between different terminals)

## SetColor
```python
Terminal.SetColor(c)
```
set the text color of future print operations to the given color
* `c`: the name of the color

## ResetColor
```python
Terminal.ResetColor()
```
set the text color back to default

## SetBackground
```python
Terminal.SetBackground(c)
```
set the background color of future print operations to the given color
* `c`: the name of the color

> *This will only affect the background of the text printed after this call, not the color of the entire background!*

## ResetBackground
```python
Terminal.ResetBackground()
```
reset the bakcground color back to default

## ResetColor
```python
Terminal.ResetColor()
```
set the text color back to default

## Available styles

* `bold`
* `dim`
* `italic`
* `underline`
* `blink`
* `invert`
* `hidden`
* `strikethrough`

(the appearance of these styles might vary between terminals)

## EnableStyle
```python
Terminal.EnableStyle(...)
```
enable the given style(s)
* `...`: the style(s)

## DisableStyle
```python
Terminal.DisableStyle(...)
```
disable the given style(s)
* `...`: the style(s)

## ResetStyle
```python
Terminal.ResetStyle()
```
resets the entire style, _**including text and background color**_