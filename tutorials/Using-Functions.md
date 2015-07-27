##Functions

Because you can't spell "functions" without "fun"!

On a more serious note, TSGL has the capability to graph mathematical functions. 

We've been working with the standard Canvas class, but there's also another type of Canvas that is very useful for this purpose.

It's affectionately called the CartesianCanvas.

Its a subclass of the Canvas class and so inherits and overrides many of the Canvas' methods as well as adds some of its own. 

This type of Canvas has a Cartesian coordinate system. What that means is that instead of the point (0, 0) being in the top-left corner of the screen like in the standard Canvas, you can now specify where you want the center to be. 

You can also draw axes on this type of Canvas which makes it a *LOT* easier to draw mathematical functions.

Let's start with a simple example:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  CartesianCanvas c(0, 0, 1000, 600, -1000, -600, 1000, 600, "Cartesian Example", FRAME);
  c.start();
  c.wait();
}
~~~

It looks eerily similar to how a Canvas is constructed, only with a few added parameters. The constructor creates a CartesianCanvas with specified origin (0, 0) and a width of 1000 and a height of 600. It then sets the left bound of the CartesianCanvas to -1000, the bottom bound to -600, the right bound to 1000, and the top bound to 600. It then gives the window a title, "Cartesian Example", and sets the timer length to FRAME.

Notice how you can set the center of the CartesianCanvas with the first two parameters. You can set it pretty much anywhere you want (within reason of course. It has to be within the range of the size of the screen.). 

As mentioned before, the CartesianCanvas handles colors, shapes, and drawing loops in much the same way as a standard Canvas does. 

Now, how can we graph mathematical functions?

Well, let's first create a drawing loop and tell the CartesianCanvas to set draw axes:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  CartesianCanvas c(0, 0, 1000, 600, -1000, -600, 1000, 600, "Cartesian Example", FRAME);
  c.start();
  c.setBackgroundColor(WHITE);  //Set the background color to white
  while(c.getIsOpen()) {
    c.drawAxes(0, 0, 100, 100);  //Draw the axes
  }
  c.wait();
}
~~~

The drawAxes() method takes in the center of the CartesianCanvas (in this case, (0, 0)) and the spacing in between the tick marks along the x-axis and the spacing in between the tick marks along the y-axis.