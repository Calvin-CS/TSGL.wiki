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
  Canvas c(0, 0, 500, 500, "Command-line Example", FRAME);
  c.start();
  c.wait();
}
~~~

Compile and run. A blank gray screen should appear.

Now, how can we add the ability to take in command-line arguments? Sounds complicated.

Its actually fairly simple:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main(int argc, char * argv[]) {
  Canvas c(0, 0, 500, 500, "Command-line Example", FRAME);
  c.start();
  c.wait();
}
~~~

Notice how we add parameters to the main method? This is the standard way to receive arguments from the command-line. The argc parameter is the number of arguments passed and the argv parameter is the array containing the arguments (with index 0 being the name of the program). 

Here's a way to get the arguments passed from the command-line and into the code:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main(int argc, char * argv[]) {
  int width = atoi(argv[1]), height = atoi(argv[2]);  //Get the width and height from the command-line
  Canvas c(0, 0, width, height, "Command-line Example", FRAME);  //Pass them as parameters
  c.start();
  c.wait();
}
~~~

Since the types of elements in argv are char pointers, we need to convert them into integers for this example in order to use them for the width and the height of the Canvas. 

atoi() converts alphabet characters into integers. 

Compile the code. Now that we have added command-line argument capabilities to our code, we *MUST* pass some of them. 

Attempting to run the code without command-line arguments now will trigger a segmentation fault (an error). 

To run a program with command-line arguments depends on your system's OS. 

If you are a Linux/Mac user, this is how you would pass them:

./nameOfCodeFile argument1 argument2 argument3 ...

This code is being run on a Linux machine, so the tutorial will continue using this format.

For Windows users, run the code through the command prompt and pass the arguments.

Whatever the case, run the code and pass two arguments: 500 500.

The screen should appear but in a different size.