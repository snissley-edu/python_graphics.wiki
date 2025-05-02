# GraphWin Class Documentation

The `GraphWin` class is a part of the `graphics.py` library and provides a graphical window for displaying graphics. A program may define any number of GraphWin objects if more than one graphics window is desired. It is built on top of the Tkinter library and supports various methods for drawing, interacting, and manipulating graphical objects.

## Class: `GraphWin`

### Constructor
```python
GraphWin(title="Graphics Window", width=200, height=200, autoflush=True)
```
- **Parameters**:
  - `title` (str): The title of the window. Default is `"Graphics Window"`.
  - `width` (int): The width of the window in pixels. Default is `200`.
  - `height` (int): The height of the window in pixels. Default is `200`.
  - `autoflush` (bool): If `True`, updates the window automatically after each action. Default is `True`.

---

### Methods

#### Window Management
- **`setBackground(color)`**
  - Sets the background color of the window.
  - **Parameter**: `color` (str): The color name or hex value.
  - **Example**: `win.setBackground("lightblue")`

- **`setCoords(x1, y1, x2, y2)`**
  - Sets the coordinate system of the window.
  - **Parameters**:
    - `x1`, `y1`: Lower-left corner coordinates.
    - `x2`, `y2`: Upper-right corner coordinates.
  - **Example**: `win.setCoords(0, 0, 10, 10)`

- **`close()`**
  - Closes the window.
  - **Example**: `win.close()`

- **`isClosed()`**
  - Returns `True` if the window is closed, otherwise `False`.
  - **Example**: `print(win.isClosed())`

- **`isOpen()`**
  - Returns `True` if the window is open, otherwise `False`.
  - **Example**: `print(win.isOpen())`

---

#### Drawing and Interaction
- **`plot(x, y, color="black")`**
  - Plots a pixel at the given coordinates in the specified color.
  - **Parameters**:
    - `x`, `y`: Coordinates of the pixel.
    - `color` (str): The color of the pixel. Default is `"black"`.
  - **Example**: `win.plot(5, 5, "red")`

- **`plotPixel(x, y, color="black")`**
  - Plots a pixel at the raw (canvas) coordinates.
  - **Parameters**:
    - `x`, `y`: Raw coordinates of the pixel.
    - `color` (str): The color of the pixel. Default is `"black"`.
  - **Example**: `win.plotPixel(100, 100, "blue")`

- **`flush()`**
  - Updates the drawing to the window.
  - **Example**: `win.flush()`

---

#### Mouse Interaction
- **`getMouse()`**
  - Waits for a mouse click and returns a `Point` object representing the click location.
  - **Example**: `click = win.getMouse()`

- **`getMouseRight()`**
  - Waits for a right mouse click and returns a `Point` object representing the click location.
  - **Example**: `click = win.getMouseRight()`

- **`checkMouse()`**
  - Returns the last mouse click as a `Point` object or `None` if no click has occurred since the last call.
  - **Example**: `click = win.checkMouse()`

- **`checkMouseRight()`**
  - Returns the last right mouse click as a `Point` object or `None` if no click has occurred since the last call.
  - **Example**: `click = win.checkMouseRight()`

---

#### Keyboard Interaction
- **`getKey()`**
  - Waits for a key press and returns it as a string.
  - **Example**: `key = win.getKey()`

- **`checkKey()`**
  - Returns the last key pressed as a string or `None` if no key has been pressed since the last call.
  - **Example**: `key = win.checkKey()`

- **`checkKeys()`**
  - Returns a set of currently pressed keys.
  - **Example**: `keys = win.checkKeys()`

---

#### Window Properties
- **`getHeight()`**
  - Returns the height of the window in pixels.
  - **Example**: `height = win.getHeight()`

- **`getWidth()`**
  - Returns the width of the window in pixels.
  - **Example**: `width = win.getWidth()`

- **`setWindowIcon(path)`**
  - Sets the window icon.
  - **Parameter**: `path` (str): Path to the icon file.
  - **Example**: `win.setWindowIcon("icon.png")`

---

#### Coordinate Transformation
- **`toScreen(x, y)`**
  - Converts world coordinates to screen (canvas) coordinates.
  - **Parameters**:
    - `x`, `y`: World coordinates.
  - **Example**: `screen_coords = win.toScreen(5, 5)`

- **`toWorld(x, y)`**
  - Converts screen (canvas) coordinates to world coordinates.
  - **Parameters**:
    - `x`, `y`: Screen coordinates.
  - **Example**: `world_coords = win.toWorld(100, 100)`

---

#### Miscellaneous
- **`setMouseHandler(func)`**
  - Sets a callback function for mouse events.
  - **Parameter**: `func` (callable): A function that takes a `Point` object as an argument.
  - **Example**: `win.setMouseHandler(myMouseHandler)`

- **`getCurrentMouseLocation()`**
  - Returns the current mouse location as a `Point` object.
  - **Example**: `location = win.getCurrentMouseLocation()`

---

### Example Usage
```python
from graphics import GraphWin, Point

# Create a graphical window
win = GraphWin("My Window", 400, 400)

# Set background color
win.setBackground("lightblue")

# Wait for a mouse click
click = win.getMouse()
print(f"Mouse clicked at: {click}")

# Close the window
win.close()
```

### Notes
- The `GraphWin` class is designed to be simple and beginner-friendly.
- It supports basic drawing, mouse interaction, and keyboard input.

--- 

For more details, refer to the source code or the accompanying documentation.