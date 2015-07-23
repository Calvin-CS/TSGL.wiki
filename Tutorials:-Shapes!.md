### Chapter I: Creating A Canvas

Let's start of with a simple Hello World program; but instead of printing to the console, we are going to print to the screen.  

The first step is to create the `Canvas` that you will be drawing to.  

```c++
#include <tsgl.h>

int main() {
    Canvas can(10);
}
```

This creates a `Canvas` with a buffer size of `10`. The buffer size limits how many objects you can draw to the screen in one frame. As we are only trying to draw one text object, it is more than we need right now.  

Now lets add the code to open the window. Don't forget to always add `glfwInit()` and `glfwTerminate()` in the main thread of every program before you call `start()`!

```c++
int main() {
    glfwInit();
    Canvas can(10);
    can.start();
    can.close();
    glfwTerminate();
}
```

Now compile and run. You should see a blank, gray window open. It can be closed either by pressing the escape key or clicking on the close button from the window manager.  

You might be asking why the call to `can.close()` didn't close the window. As long as the window is still running, `close()` will block and wait for the user to close the window. If you want to close the window without user interaction, you can call `end()`, which will stop the rendering cycle. However, a call to `end()` alone will not close the window. A call to `close()` is necessary to close the window and clean up memory.  

In the previous example, we used `can.close()` to wait for the user to close the window. If we didn't, the window would be forced to close as our program would reach the end of `main()` and quit.  

Now that we have a `Canvas`, it is time to put something on it. We want to print "Hello World", which requires a call to `drawText()`. First, we pick a font, then give it a string to print.

```c++
int main() {
    glfwInit();
    Canvas can(10);
    can.start();

    can.setFont("freefont/FreeSerif.ttf");
    can.drawText(L"Hello World!", 50, 50, 32);

    can.close();
    glfwTerminate();
}
```

`drawText()` takes a string to print, the X and Y coordinates on the screen, a font size in pixels, and an optional color. Note the capital `L` in front of the string. This specifies that the string can store Unicode characters, and is required for `drawText()`

You can experiment with some built in colors like this:  

```c++
    can.drawText(L"Hello World!", 50, 50, 32, BLACK);
    can.drawText(L"Foo", 50, 100, 32, GREY);
    can.drawText(L"Bar", 50, 150, 32, WHITE);
```

We will get into creating custom colors in Chapter 3.

Next - Chapter 2: Shapes and Timers