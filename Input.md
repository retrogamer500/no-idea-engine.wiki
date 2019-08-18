To access keyboard or mouse input, you can access the input object. The input object is stored as a reference within the game and can be accessed by `game.getInput()`. The Input class contains a list of static integers which represent each keyboard and mouse button. The full list of constants can be found within the source code [here](https://github.com/retrogamer500/no-idea-engine/blob/master/src/main/java/net/loganford/noideaengine/Input.java).

Note that the mouse position methods here return the mouse position relative to the window. To get the mouse position relative to the view, call `scene.getView().getMouseX()` or `scene.getView().getMouseY()`. With the exception `getGlfwMouseX()` and `getGlfwMouseY()`, the methods which return the state of the input should not change within the same frame. 

## Method Documentation

* `mousePressed(int button)`: Checks if a certain mouse button has been pressed within the last frame.
* `mouseReleased(int button)`: Checks if a certain mouse button has been released within the last frame.
* `mouseDown(int button)`: Checks if a certain mouse button is being held down.
* `keyPressed(int key)`: Checks if the key with a certain key code has been pressed within the last frame.
* `keyReleased(int key)`: Checks if the key with a certain key code has been released within the last frame.
* `keyDown(int key)`: Checks if the key with a certain key code is being held down.
* `enable()`: Enables input after a call to `disable()`.
* `disable()`: Disables input for the rest of the frame.
* `getMouseX()` and `getMouseY()`: Returns the X and Y position of the mouse in the window.
* `getMouseXLast()` and `getMouseYLast()`: Returns the X and Y positions of the mouse in the previous frame.
* `getMouseDeltaX()` and `getMouseDeltaY()`: If the mouse is captured by the window, returns how much the the mouse has been moved since the previous frame. Useful for implementing mouse look. If the mouse is not captured, these methods will always return 0.
* `getGlfwMouseX()` and `getGlfwMouseY()`: Returns the raw position of the mouse within the window. These methods may return different values within the same frame if the mouse is moved while the frame is being updated.
* `getMouseScrollX()` and `getMouseScrollX()`: Returns a float representing how much the mouse wheel (or touch pad on laptops) has scrolled since the previous frame.