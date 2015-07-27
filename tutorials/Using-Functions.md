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
  CartesianCanvas c(0, 0, 1000, 600, 0, 0, 6, 3, "Cartesian Example", FRAME);
  c.start();
  c.wait();
}
~~~

It looks eerily similar to how a Canvas is constructed, only with a few added parameters. 