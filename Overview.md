# Overview

Welcome to the **Python Graphics Library** documentation! This library provides a simple, object-oriented interface for creating 2D graphics in Python. It is designed to be beginner-friendly and is built on top of the Tkinter library. It was originally written by John Zelle for use with the book "Python Programming: An Introduction to Computer Science" (Franklin, Beedle & Associates). Over the years various modifications and additions have been made to further support our Computer Programming 1 & 2 courses. Here you will find our most recent version of the library. This wiki is to serve as a reference to the functionality provided in the library. See the comments in the file for installation instructions.

There are two kinds of objects in the library. The GraphWin class implements a window where drawings can be done, and various graphics objects are provided that can be drawn into a GraphWin.The library supports a variety of graphical objects, animations, and user interactions.

---

## Features

- **Graphical Window (`GraphWin`)**: Create and manage graphical windows for drawing.
- **Basic Shapes**: Draw points, lines, circles, rectangles, polygons, and more.
- **Text and Input**: Add text and input fields to your graphics.
- **Images**: Load, display, and manipulate images.
- **Mouse and Keyboard Interaction**: Handle mouse clicks and key presses.
- **Coordinate Transformation**: Easily map between world and screen coordinates.
- **Animations**: Move and update graphical objects for animations.

---

## Getting Started

Here is a simple example to create a graphical window and draw a circle:

```python
from graphics import *

def main():
    # Create a graphical window
    win = GraphWin("My Circle", 300, 300)

    # Draw a circle
    circle = Circle(Point(150, 150), 50)
    circle.setFill("blue")
    circle.draw(win)

    # Wait for a mouse click before closing
    win.getMouse()
    win.close()

main()
```

---

## Classes and Objects

The library provides the following key classes:

- **GraphWin**: The main window for displaying graphics.
- **Point**: Represents a point in 2D space.
- **Line**: Represents a line segment between two points.
- **Circle**: Represents a circle with a center and radius.
- **Rectangle**: Represents a rectangle defined by two opposite corners.
- **Polygon**: Represents a polygon with multiple vertices.
- **Text**: Displays text at a specified location.
- **Entry**: Provides a text input field.
- **Image**: Displays and manipulates images.

