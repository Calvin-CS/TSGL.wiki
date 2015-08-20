***STILL A WORK IN PROGRESS***

***Linux/Mac users:*** Follow the steps from the previous tutorials. Name the folder "Tutorial9" and the file "thread.cpp". Replace "program" in the "TARGET" line of the Makefile with "thread".

***Windows users:*** Follow the steps from the previous tutorials. Name the Solution folder "Tutorial9" and the Visual Studio project "Threads". After adding the Property sheet, name the .cpp file "thread.cpp".

***All three platforms:*** Follow the steps in the [[Building Programs]] page on how to compile and run the program (Linux/Mac users, this is a single-file program). 

End of the line, folks.

We've seen how TSGL draws shapes, handles colors, text, I/O events, and command-line arguments.

Now...how exactly does threading come into play in this library?

TSGL does stand for "Thread-Safe Graphics Library."

Where is the threading?

The threading is in rendering, as well as in the Canvas. 

There is a renderThread inside of the Canvas that draws things onto the Canvas. There is also a main thread that creates and initializes a Canvas itself. A mutex locks access to the draw buffer of the Canvas so only one thread has access at a time to it. With mutexes, and the OMP library (which enables multithreading of drawings), threads can safely render onto the same Canvas without running into the hazards of multithreading (race conditions, livelock, deadlock, and so forth...). 

Now, how can we utilize threading in our drawings? 

Simple. Let's first write some skeleton code:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(100, 100, 500, 500, "Threading");
  c.start();
  c.wait();
}

~~~

Compile and run. A gray screen should appear.

Now, lets add an extra '''#include''' directive:

~~~{.cpp}
#include <tsgl.h>
#include <omp.h>
using namespace tsgl;

int main() {
  Canvas c(100, 100, 500, 500, "Threading");
  c.start();
  c.wait();
}

~~~

This '''#include''' directive enables us to use OMP library functions such as omp_get_num_threads() and omp_get_thread_num(), as well as allow us to utilize the #pragma directive which enables us to write blocks of code that should be executed in parallel. 

 
***Get each pixel from a Canvas, change it a different color based off of the thread's ID. Use command-line arguments for the number of threads and the width and height of the Canvas. Use I/O for the clearing of the Canvas to a different color and the drawing of a shape with text in the center ("That's all, folks!"). The drawing loop will change the pixels a different color.***