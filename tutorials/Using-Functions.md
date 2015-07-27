##Functions

Because you can't spell "functions" without "fun"!

On a more serious note, TSGL has the capability to graph mathematical functions. 

We've been working with the standard Canvas class, but there's also another type of Canvas that is very useful for this purpose.

It's affectionately called the CartesianCanvas.

Its a subclass of the Canvas class and so inherits and overrides many of the Canvas' methods as well as adds some of its own. 

This type of Canvas has a Cartesian coordinate system. What that means is that instead of the point (0, 0) being in the top-left corner of the screen like in the standard Canvas, you can now specify where you want the center to be. 

You can also draw axes on this type of Canvas which makes it a *LOT* easier to draw mathematical functions.

Create a file a name it math.cpp. 

Let's start with a simple example:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  CartesianCanvas c(0, 0, 500, 500, -5, -5, 5, 50, "Cartesian Example", FRAME);
  c.start();
  c.wait();
}
~~~

Compile the code and run it. A blank gray screen should pop up.

Looking at the code, it looks eerily similar to how a Canvas is constructed but with a few added parameters. The constructor creates a CartesianCanvas with specified origin (0, 0) and a width of 500 and a height of 500. It then sets the left bound of the CartesianCanvas to -5, the bottom bound to -5, the right bound to 5, and the top bound to 50. It then gives the window a title, "Cartesian Example", and sets the timer length to FRAME.

Notice how you can set the center of the CartesianCanvas with the first two parameters. You can set it pretty much anywhere you want (within reason of course. It has to be within the range of the size of the screen.). 

You can also set the bounds of the graph in order to fit it to the screen. 

As mentioned before, the CartesianCanvas handles colors, shapes, and drawing loops in much the same way as a standard Canvas does. 

Now, how can we graph mathematical functions?

Well, let's first create a drawing loop and tell the CartesianCanvas to draw axes:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  CartesianCanvas c(0, 0, 500, 500, -5, -5, 5, 50, "Cartesian Example", FRAME);
  c.start();
  c.setBackgroundColor(WHITE);  //Set the color to white to see the axes better
  while(c.getIsOpen()) {
    c.drawAxes(0, 0, 1, 5);
  }
  c.wait();
}
~~~

Recompile and run. The screen should pop up with a white background and axes drawn.

The drawAxes() method takes in the center of the CartesianCanvas (in this case, (0, 0)) and the spacing in between the tick marks along the x-axis and the spacing in between the tick marks along the y-axis.

Now, let's graph a function!

Wait...how do we do that?

It's rather simple really. TSGL comes with a predefined Function class that draws the graph of a generic function.

To draw a specific mathematical function, we must inherit from this class:

~~~{.cpp}
class CotangentFunction : public Function {

};
~~~  

The subclass, CotangentFunction, inherits the necessary methods from Function in order to draw the Cotangent function. 

In particular, we need this method from the Function class:

~~~{.cpp}
virtual Decimal valueAt(Decimal x) const = 0;
~~~

This method is called an "abstract method." It can't be used on its own because there is no definition provided to it in the Function class. 

However, any subclass that inherits from the Function class can (and *MUST*) provide a definition to this method.

That's exactly what we're going to do in the CotangentFunction class:

~~~{.cpp}
class CotangentFunction : public Function {
 public:
    virtual Decimal valueAt(Decimal x) const {
      return cos(x) / sin(x);  //This is how the Cotangent function defined
    }
};
~~~

As you can see, we define the valueAt() function and then return the cotangent function in the definition. 

TSGL predefines the Power, Square Root, Sine, Cosine, Tangent, Absolute Value, Exponential, Natural Log, Common Log, Ceiling, Floor, and Round functions in a similar fashion. 

It does not predefine the Cotangent function, which is why we had to define it ourselves.

Continuing forward, we can place the class declaration above our main method like so:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

class CotangentFunction : public Function {
 public:
    virtual Decimal valueAt(Decimal x) const {
      return cos(x) / sin(x);
    }
};

int main() {
  CartesianCanvas c(0, 0, 500, 500, -5, -5, 5, 50, "Cartesian Example", FRAME);
  c.start();
  c.setBackgroundColor(WHITE);
  while(c.getIsOpen()) {
    c.drawAxes(0, 0, 1, 5);
  }
  c.wait();
}
~~~

Now we are ready to graph the Cotangent function!

To do so, simply create an instance of the CotangentFunction class and then pass it to the drawFunction() method from the CartesianCanvas object:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

//Class definition of the Cotangent function
class CotangentFunction : public Function {
 public:
    virtual Decimal valueAt(Decimal x) const {
      return cos(x) / sin(x);
    }
};

//Main program
int main() {
  CartesianCanvas c(0, 0, 500, 500, -5, -5, 5, 50, "Cartesian Example", FRAME);
  c.start();
  c.setBackgroundColor(WHITE);
  CotangentFunction cot;  //Create an instance of the CotangentFunction class
  while(c.getIsOpen()) {
    c.drawAxes(0, 0, 1, 5);
    c.drawFunction(cot, FRAME); //Draw it onto the CartesianCanvas
  }
  c.wait();
}
~~~

Recompile and run. The graph of the Cotangent function should be drawn!

It's a little slow though....how can we speed up the drawing?

Well, take a look at the drawFunction() method:

~~~{.cpp}
c.drawFunction(cot, FRAME);
~~~

It takes two parameters: An instance of the class of the function to draw (in this case, the Cotangent function), and the time to sleep in between plotting points of the function. What the second parameter entails is the time it takes to draw a point of the function. 

In this case, it takes a FRAME of a second in order to draw a point of the Cotangent function. (1/60th of a second).

To make it go faster, simply change the second parameter:

~~~{.cpp}
c.drawFunction(cot, FRAME/2);
~~~

This makes it so that a point is drawn every FRAME/2 of a second (or 1/30th of a second).

See Function.h for more information on the predefined functions in TSGL.

If you ever want to graph a mathematical function that is not predefined, you will have to define it yourself in the same way as we did for the Cotangent function. 

You can also add your predefined function to the Function.h file so that way others can utilize it too!

Please note: The CartesianCanvas is perfect for drawing mathematical functions, the standard Canvas is not. Consider the standard Canvas as perfect for drawing animation loops and other things and the CartesianCanvas as perfect for drawing mathematical functions.

That completes this tutorial!

In the next tutorial,"Using Keyboard & Mouse", we take a look at how to handle keyboard and mouse events!