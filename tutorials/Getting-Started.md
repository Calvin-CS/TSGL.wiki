##Getting Started

So, you've downloaded and installed TSGL. Congrats! Now what? Well, there's a *lot* you can do with TSGL. For now, let's start by making a simple Hello World program!

Start off by creating a file in TSGL's 'bin' folder and call it hello.cpp.

We'll be writing in C++, so let's place our #include and using directives:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;
~~~

tsgl.h contains all of the necessary files needed in order to use the TSGL library. This includes vital class header files such as those for the Canvas class and the Timer class. TSGL also has its own namespace which must be used when using the TSGL library.

Moving forward, let's add some code that will create and initialize a Canvas. A Canvas is essentially a screen that draws and displays whatever it is that you want to draw and display. There's a special kind of Canvas, the CartesianCanvas, that we will look at later on. 

For now, let's focus on the normal Canvas:

~~~{.cpp}
int main() {
  Canvas c(0, 0, 200, 300, "Hello World!", FRAME);
  c.start();
  c.wait();
}
~~~

This is essentially the skeleton code for any TSGL program. Let's break it down. In the main method, a Canvas object is created centered at (0, 0) (on your monitor) with a width of 200 and a height of 300. It has a title, "Hello World!" and its timer is set to expire once every FRAME seconds. What that means is that every FRAME of a second the Canvas will update itself. FRAME is a constant for 1/60. So, the timer will expire once every 1/60th of a second and the Canvas will update and draw something. 

If you omit the timer parameter then it will not be set (the default time will be 0.0 seconds). 

The c.start() and c.wait() statements tell the Canvas to start drawing and then wait to close once it has completed drawing.

In between the c.start() and c.wait() statements is where the magic happens. We will place a new statement which will draw text to the Canvas:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 200, 300, "Hello World!", FRAME);
  c.start();
  c.setFont("assets/freefont/FreeMono.ttf");
  c.drawText("Hello World!", 50, 150, 20, BLACK);
  c.wait();
}

~~~

c.setFont() sets the font of the text to draw. (*NOTE* If you ever want to draw text, make sure you set the font first! See the freetype folder located in the assets folder of the TSGL source code for available fonts.).

c.drawText() draws text to the Canvas with the top left part of the text starting at (50, 150) and then it is drawn 20 pixels wide in black (BLACK is a TSGL color constant. There are multiple color constants available such as RED, BLUE, ORANGE, and so on. We will take a look at these later.).

Our code is now complete! Compile the code, and then once it has compiled correctly, run it. A window should pop up with "Hello World!" located in the center. To close the window, press the ESC key or click the 'x' in one of the corners.

Please note that the c.start() and c.wait() methods *MUST* be used at least once when working with the Canvas class. Bad things will happen if you do not have these methods and decide to draw something on a Canvas.

Also, the special Canvas, CartesianCanvas, handles text in much the same way as the standard Canvas does (but on a Cartesian coordinate system instead). 

You've just made your first TSGL project, congratulations!

Next up, in "Using Shapes", we take a look at how to draw shapes onto a Canvas.