***STILL A WORK IN PROGRESS***

Love giving commands? This is the page for you!

To begin, in the "tests" subfolder of the "src" folder of the TSGL source code there are a plethora of tests that you can launch individually.

Some of these tests take in command-line arguments. Command-line arguments are values which you pass whenever you execute a test file from the command-line (for Linux: ./testName argument1 argument2 ...). 

These arguments can change something within the code; this ranges from the width and height of the Canvas screen to the number of threads to use when drawing something.

How do we give command-line capabilities to new animations though?

We're about to find out.

Begin by creating a file and name it command.cpp.

Let's start with skeleton code:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 500, "Command-line Example" FRAME);
  c.start();
  c.wait();
}
~~~

Compile and run. A blank gray screen should appear.

