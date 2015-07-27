Let's get down to the "key" points here.

You can add I/O interaction to any animation that you draw on a Canvas/CartesianCanvas. That includes keyboard and mouse events only. 

"Is that done using magic??" You may be asking us.

Actually, it's done in a rather simple method using code. 

Create a file and name it IO.cpp.

Let's begin by creating and initializing a Canvas object:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 500, "I/O Example", FRAME);
  c.start();
  c.wait();
}
~~~

Compile and run. A blank screen should appear.

Now, if you've taken a look at the Doxygen documentation for Canvas, you may have seen that it has two methods: "bindToButton()" and "bindToScroll()".

These two methods are where the I/O magic happens.

They allow us to bind keys, mouse buttons, and the mouse scroll wheel to a Canvas which will allow us to have I/O capabilities in our animations. 

But how do these methods work? 

Well, before I answer that, allow me to explain a crucial aspect of these methods: Lambda functions.

Taken from http://en.cppreference.com/w/cpp/language/lambda, a Lambda function:
"Constructs a closure: an unnamed function object capable of capturing variables in scope."

What does that mean? It is essentially a function within a function that takes in variables that are in scope. 

"Okay, great" you may be thinking "but how does this relate to the methods?"

In order to do I/O stuff, the two methods take in Lambda functions as a parameter. Then, in the method, the passed key and action are associated with the corresponding Lambda function (*ONLY* for bindToButton(). In the bindToScroll(), the Lambda function is the only parameter.). 

Let's look at an example to make it clear:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 500, "I/O Example", FRAME);
  c.start();
  //This variable is in the scope of the Lambda function; they can be passed in.
  bool switch1 = false;

  //Bind the left mouse button so that when it's pressed, the boolean switch is set to true.
  c.bindToButton(TSGL_MOUSE_LEFT, TSGL_PRESS, [&switch1]() {
     switch1 = true;
  });

  //Bind the left mouse button again so that when it's released, the boolean switch is set to false.
  c.bindToButton(TSGL_MOUSE_LEFT, TSGL_RELEASE, [&switch1]() {
    switch1 = false;
  });

  //Drawing loop
  while(c.getIsOpen()) {
    c.sleep();
    if(switch1) {
    c.drawText("YES", 250, 250, 30, GREEN);
    } else {
    c.drawText("NO", 250, 250, 30, RED);
    }
    c.clear();
  }
  c.wait();
}
~~~

Compile and run. 
As you can see, whenever the left mouse button is clicked, the boolean variable "switch" is set to true and when the left mouse button is released it is set to false. 

The mouse click and release event are associated with the Lambda functions that set a boolean variable to true and false (respectively). 

Now, how do we get the Canvas to draw stuff once the mouse button is clicked? 

Let's make a drawing loop:
~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 500, "I/O Example", FRAME);
  c.start();
  //This variable is in the scope of the Lambda function; they can be passed in.
  bool switch1 = false;

  //Bind the left mouse button so that when it's pressed, the boolean switch is set to true.
  c.bindToButton(TSGL_MOUSE_LEFT, TSGL_PRESS, [&switch1]() {
     switch1 = true;
  });

  //Bind the left mouse button again so that when it's released, the boolean switch is set to false.
  c.bindToButton(TSGL_MOUSE_LEFT, TSGL_RELEASE, [&switch1]() {
    switch1 = false;
  });
  
  //Drawing loop
  while(c.getIsOpen()) {
  c.sleep();  
  int x = c.getMouseX(), y = c.getMouseY();  //Store the x and y-coordinates of the mouse
  if(switch1) {
    c.drawCircle(x, y, 20, 32, BLACK, true); 
  }
  }
  c.wait();
}
~~~

Compile and run the code. Now, click on the left mouse button while the mouse is on the screen. A black, filled-in circle should appear wherever you clicked!

You can even hold down the left mouse button and drag the mouse over the screen and multiple black circles will be drawn!

Now, how can we clear the Canvas? There are a lot of black circles lying around. We can't have a cluttered Canvas, now can we?

We can use the spacebar to clear the Canvas. 

To do so, we can bind the spacebar on-press event to the can.clear() call in a Lambda function:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 500, "I/O Example", FRAME);
  c.start();
  //This variable is in the scope of the Lambda function; it can be passed in.
  bool switch1 = false;

  //Bind the left mouse button so that when it's pressed, the boolean switch is set to true.
  c.bindToButton(TSGL_MOUSE_LEFT, TSGL_PRESS, [&switch1]() {
     switch1 = true;
  });

  //Bind the left mouse button again so that when it's released, the boolean switch is set to false.
  c.bindToButton(TSGL_MOUSE_LEFT, TSGL_RELEASE, [&switch1]() {
    switch1 = false;
  });

  //Bind the spacebar so that when it's pressed, the Canvas is cleared.
  //(Yes, you can also pass in the Canvas as a parameter to the Lambda function).
  //ANY variable that is in the scope of the Lambda function can be passed as a parameter.
  c.bindToButton(TSGL_SPACE, TSGL_PRESS, [&c]() {
    c.clear();
  });
    
  //Drawing loop
  while(c.getIsOpen()) {
  c.sleep();  
  int x = c.getMouseX(), y = c.getMouseY();  //Store the x and y-coordinates of the mouse
  if(switch1) {
    c.drawCircle(x, y, 20, 32, BLACK, true); 
  }
  }
  c.wait();
}
~~~

Draw a bunch of circles on the screen, press the spacebar, and draw another circle. The circles that you drew on the screen will be cleared and the new one will be drawn.

This is because after each successive frame, the Canvas draws something onto the Canvas. When you clear the screen without drawing anything after clearing, it won't clear the screen immediately until something else is drawn afterwards. 

To make the clearing more automatic, draw something after the conditional statement in the drawing loop:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 500, "I/O Example", FRAME);
  c.start();
  //This variable is in the scope of the Lambda function; it can be passed in.
  bool switch1 = false;

  //Bind the left mouse button so that when it's pressed, the boolean switch is set to true.
  c.bindToButton(TSGL_MOUSE_LEFT, TSGL_PRESS, [&switch1]() {
     switch1 = true;
  });

  //Bind the left mouse button again so that when it's released, the boolean switch is set to false.
  c.bindToButton(TSGL_MOUSE_LEFT, TSGL_RELEASE, [&switch1]() {
    switch1 = false;
  });

  //Bind the spacebar so that when it's pressed, the Canvas is cleared.
  //(Yes, you can also pass in the Canvas as a parameter to the Lambda function).
  //ANY variable that is in the scope of the Lambda function can be passed as a parameter.
  c.bindToButton(TSGL_SPACE, TSGL_PRESS, [&c]() {
    c.clear();
  });
    
  //Drawing loop
  while(c.getIsOpen()) {
  c.sleep();  
  int x = c.getMouseX(), y = c.getMouseY();  //Store the x and y-coordinates of the mouse
  if(switch1) {
    c.drawCircle(x, y, 20, 32, BLACK, true); 
  }
  c.drawLine(10, 20, 30, 40, RED);
  }
  c.wait();
}
~~~

Now redraw a bunch of circles and hit the spacebar. The circles are cleared automatically!

This is because of the drawLine() statement under the conditional. After the circles are all drawn, the Canvas draws a red line. If you press the spacebar after drawing the circles, the Canvas will clear the screen and then redraw the red line. 

You can also bind the mouse scroll wheel using the bindToScroll() method. All it takes is a Lambda function. You can check out an excellent example of using bindToScroll() method in testMandelbrot. 

In sum, in order to do animations with I/O capabilities, you need to use bindToButton() for keyboard and mouse button events and bindToScroll() for mouse scroll wheel events. 

See Keynums.h for constants that are mapped to specific keys on the keyboard as well as are mapped to the mouse buttons and scroll wheel. 

The CartesianCanvas handles I/O in exactly the same way as the standard Canvas does (since it is a subclass of the Canvas class). 

That completes this tutorial!

Next up, we take a look at using command-line arguments in our animations.