TSGL has a wide assortment of shapes. Rectangles, triangles, concave and convex polygons are just some of the shapes that you can draw. Each shape has its own class that inherits from a generalized Shape class. To draw a given shape, the Canvas class has draw methods that will create and draw a corresponding shape on a Canvas object as well as shapes that do not have classes of their own (circles, for example).

This means that you do not have to create a shape object and then draw it on the Canvas; the draw methods built into the Canvas class take care of that for you and draw the shape accordingly.

Let's look at some examples. 

***Linux/Mac user:*** Create a new folder and name it "Tutorial2". Create a file inside of that folder and call it "shapes.cpp". Copy over the generic Makefile from the TSGL-master folder and change the "TARGET" line so that it now says "shapes" instead of "program".

***Windows users:*** Create a Solution folder and name it "Tutorial2". Add a Visual Studio project to that folder and name it "Shape". Go to the Property Manager and right click on that project. Add the testProperties Property sheet (located in the TSGL-master folder). Go back to the Solution Explorer and open up Tutorial2. Add a .cpp to Shape and name it "shapes.cpp".

***All three platforms:*** Follow the steps in the [[Building Programs]] page on how to compile and run the program (Linux/Mac users, this is a single-file program). 

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 600, "Shapes!");
  c.start();
  c.drawCircle(250, 300, 50, 32);
  c.wait();
}
~~~

Compile and run it. A window should appear with a circle drawn in the center. 

The drawCircle() method takes these parameters:

* x-coordinate for the center of the circle (```250```).
* y-coordinate for the center of the circle (```300```).
* The radius of the circle (```50```).
* The resolution of the circle (32 or 64; 64 makes it look nicer and smoother) (```32```). 
* The color of the circle (optional parameter; set to ```BLACK``` by default).
* A boolean that determines whether the circle is filled or not (optional parameter; set to ```true``` by default). 

The drawCircle() function lets you specify the two optional arguments; the color to be used (default ```BLACK```) and a boolean indicating whether the circle should be filled (default ```true```) like so:

~~~{.cpp}
  c.drawCircle(250, 300, 50, 32, RED, false);  //Color = RED, filled = false
~~~

Rectangles are drawn in a similar fashion:

~~~{.cpp}
  c.drawRectangle(50, 100, 100, 200);
~~~

drawRectangle() takes in these parameters:

* x-coordinate for the top left corner of the rectangle (```50```).
* y-coordinate for the top left corner of the rectangle (```100```).
* x-coordinate for the bottom right corner of the rectangle (```100```).
* y-coordinate for the bottom right corner of the rectangle (```200```).
* The color of the rectangle (optional parameter; set to ```BLACK``` by default).
* A boolean that determines whether the rectangle is filled or not (optional parameter; set to ```true``` by default).

How about a triangle? Well:

~~~{.cpp}
  c.drawTriangle(150, 100, 250, 200, 150, 300);
~~~

drawTriangle() takes in these parameters:

* x-coordinate for the first point of the triangle (```150```).
* y-coordinate for the first point of the triangle (```100```).
* x-coordinate for the second point of the triangle (```250```).
* y-coordinate for the second point of the triangle (```200```).
* x-coordinate for the third point of the triangle (```150```).
* y-coordinate for the third point of the triangle (```300```).
* The color of the triangle (optional parameter; set to ```BLACK``` by default).
* A boolean that determines whether the triangle is filled or not (optional parameter; set to ```true``` by default).

In essence, whenever you draw a shape, the first few parameters are for the x and y-coordinates of the points of the shape and the last two are optional and are for the color and whether or not it should be filled.

Putting all of this code together:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 600, "Shapes!");
  c.start();
  c.drawCircle(250, 300, 50, 32);  //Circle
  c.drawRectangle(50, 100, 100, 200);  //Rectangle
  c.drawTriangle(150, 100, 250, 200, 150, 300);  //Triangle
  c.wait();
}
~~~

Compile and run it. A filled black circle, triangle, and rectangle should appear on a gray screen.

You can also draw regular lines:

~~~{.cpp}
c.drawLine(10, 20, 30, 40, PURPLE);
~~~

drawLine() takes in these parameters:

* x-coordinate of the first point of the line (```10```).
* y-coordinate of the first point of the line (```20```).
* x-coordinate of the second point of the line (```30```).
* y-coordinate of the second point of the line (```40```).
* The color of the line (```PURPLE```) (optional parameter; set to ```BLACK``` by default.).

Check out the documentation for the [Canvas](http://calvin-cs.github.io/TSGL/html/_canvas_8h_source.html) class in the [[TSGL API]] page to learn more about its various shape drawing methods. You can also look at the various classes for the shapes to learn more about how the shapes are actually drawn onto the Canvas.

As we have said, there is a special Canvas called the CartesianCanvas. That draws shapes in exactly the same way as the normal Canvas does (but on a Cartesian coordinate system).

We will take a closer look at the CartesianCanvas in the "Using Functions" tutorial.

That concludes this tutorial! 

In the next tutorial, [[Using Text]], you get to learn about text! 