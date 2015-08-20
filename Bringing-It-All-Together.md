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

There is a thread that draws things onto the Canvas. There is also a main thread that creates and initializes a Canvas itself. A mutex locks access to the draw buffer of the Canvas so only one thread has access at a time to it. With mutexes, and the OMP library (which enables multithreading of drawings), threads can safely render onto the same Canvas without running into the hazards of multithreading (race conditions, livelock, deadlock, and so forth...). 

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

In ```tsgl.h```, several .h files are also included. Some of these files already ```#include``` the header file needed in order to use the OMP library: ```#include <omp.h>```. This ```#include``` directive enables us to use OMP library functions such as ```omp_get_num_threads()``` and ```omp_get_thread_num()``` (which gets the number of threads spawned and the id number of a thread, respectively) as well as allow us to utilize the ```#pragma``` directive which enables us to write blocks of code that should be executed in parallel. 

Now, we've seen drawing loops in the tutorial, [[Animation Loops]], but we aren't going to be adding one to this code. Instead, we are going to do something a little differently:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

void drawTutorial(Canvas & can) {

}

int main() {
  Canvas c(100, 100, 500, 500, "Threading");
  c.start();
  drawTutorial(c);
  c.wait();
}

~~~

Let us explain what we did differently. We added a function stub ( ```drawTutorial()``` ) that takes in a reference to a Canvas object. 

This enables us to do a lot more with rendering as we will see shortly.

For now, let's define the function so that it actually draws something onto the passed Canvas:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

void drawTutorial(Canvas & can) {
   ColorFloat color = RED;
   for(unsigned i = 0; i < can.getWindowWidth(); i++) {
      for(unsigned j = 0; j < can.getWindowHeight(); j++) {
         can.drawPoint(i, j, color);
      }
   }
}

int main() {
  Canvas c(100, 100, 500, 500, "Threading");
  c.start();
  drawTutorial(c);
  c.wait();
}

~~~

Re-compile and run. The screen should now be red.

The function will take in our created Canvas, ```c```, and will take each pixel from ```c``` and color it red. 

Looking at the code, there really isn't much threading involved. We have the main thread creating and initializing a Canvas object, and we have a thread rendering stuff onto the Canvas. 

Well, that is because we haven't added a parallel block to our function:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

void drawTutorial(Canvas & can) {
   ColorFloat color = RED;
   #pragma omp parallel num_threads(4)
   {
     for(unsigned i = 0; i < can.getWindowWidth(); i++) {
        for(unsigned j = 0; j < can.getWindowHeight(); j++) {
           can.drawPoint(i, j, color);
        }
     }
   }
}

int main() {
  Canvas c(100, 100, 500, 500, "Threading");
  c.start();
  drawTutorial(c);
  c.wait();
}

~~~

Re-compile and run. The screen should still be red. 

Let's take a look at the parallel block: 

~~~{.cpp}
   ColorFloat color = RED;
   #pragma omp parallel num_threads(4)
   {
     for(unsigned i = 0; i < can.getWindowWidth(); i++) {
        for(unsigned j = 0; j < can.getWindowHeight(); j++) {
           can.drawPoint(i, j, color);
        }
     }
   }
~~~

```color``` is set to ```RED```, and a parallel block is made with ```4``` threads. Each thread will take a portion of the two ```for``` loops and color a pixel ```RED```. 

This is nice and all....but we can't really visualize the four threads coloring different pixels. We know they are coloring them ```RED```, but which ones?

Let's add some more code to better visualize this:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

void drawTutorial(Canvas & can) {
  //Store width and height of screen for ease of use
  const unsigned int WIDTH = can.getWindowWidth(), HEIGHT = can.getWindowHeight();
  //Parallel block
  #pragma omp parallel num_threads(4)
  {
    //Current thread id & number of threads
    float tid = omp_get_thread_num(), nthreads = omp_get_num_threads();
    //Where does the current thread start rendering?
    unsigned bstart = tid*(WIDTH / nthreads);
    //Where does it end?
    unsigned bend = (tid==nthreads) ? WIDTH - 1 : bstart + WIDTH / nthreads;
    //Give it a color
    ColorFloat color = Colors::highContrastColor(tid);
    //Color the pixels
    for (unsigned i = bstart; i <= bend; i++) {
      for (unsigned int j = 0; j <= HEIGHT; j++) {
        can.drawPoint(i, j, color);
      }
    }
  }
}

int main() {
  Canvas c(100, 100, 500, 500, "Threading");
  c.start();
  drawTutorial(c);
  c.wait();
}

~~~
Recompile and run. There should now be four differently colored sections!

Since the changes were made only to ```drawTutorial()```, let's take a closer look at that function:

~~~{.cpp}
void drawTutorial(Canvas & can) {
  //Store width and height of screen for ease of use
  const unsigned int WIDTH = can.getWindowWidth(), HEIGHT = can.getWindowHeight();
  //Parallel block
  #pragma omp parallel num_threads(4)
  {
    //Current thread id & number of threads
    float tid = omp_get_thread_num(), nthreads = omp_get_num_threads();
    //Where does the current thread start rendering?
    unsigned bstart = tid*(WIDTH / nthreads);
    //Where does it end?
    unsigned bend = (tid==nthreads) ? WIDTH - 1 : bstart + WIDTH / nthreads;
    //Give it a color
    ColorFloat color = Colors::highContrastColor(tid);
    //Color the pixels
    for (unsigned i = bstart; i <= bend; i++) {
      for (unsigned int j = 0; j <= HEIGHT; j++) {
        can.drawPoint(i, j, color);
      }
    }
  }
}

~~~

We first store the width and height of the Canvas in constants for ease of use. Then, we create our parallel block with ```4``` threads. Then, we store the current thread's id in ```tid``` and the number of threads created in ```nthreads```. Then, we calculate a starting point for the current thread based off of its id number times the width of the Canvas divided by the number of threads (```tid * (WIDTH / nthreads)```) and we store it in ```bstart```. We then calculated an end point for the current thread and store it in ```bend```. Then, we choose a color based off of the current thread's id number and store it in ```color```. The first ```for``` loop is set to run from ```bstart``` to ```bend``` while the second is set from 0 to the height of the Canvas (```HEIGHT```). Then the current thread in the block draws its set of points from ```bstart``` to ```bend``` with its color ```color```.

This function allows us to see the threads coloring different sections of the Canvas and thereby make it ***MUCH*** easier to visualize.

How about we add some functionality to this drawing? We can add support for command-line arguments so that there can be more than ```4``` threads rendering and they can render in a loop:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

void drawTutorial(Canvas & can) {
  //Store width and height of screen for ease of use
  const unsigned int WIDTH = can.getWindowWidth(), HEIGHT = can.getWindowHeight();
  //Parallel block
  #pragma omp parallel num_threads(4)
  {
    //Current thread id & number of threads
    float tid = omp_get_thread_num(), nthreads = omp_get_num_threads();
    //Where does the current thread start rendering?
    unsigned bstart = tid*(WIDTH / nthreads);
    //Where does it end? 
    unsigned bend = (tid==nthreads) ? WIDTH - 1 : bstart + WIDTH / nthreads;
    //Give it a color
    ColorFloat color = Colors::highContrastColor(tid);
    //Color the pixels
    for (unsigned i = bstart; i <= bend; i++) {
      for (unsigned int j = 0; j <= HEIGHT; j++) {
        can.drawPoint(i, j, color);
      }
    }
  }
}

//Adding command-line argument support...
int main(int argc, char * argv[]) {
  int width = (argc > 1) ? atoi(argv[1]) : 700;
  int height = (argc > 2) ? atoi(argv[2]) : 800;
  if(width <= 0 || height <= 0) {
    width = height = 900;
  }
  //Threads...
  int threads = (argc > 3) ? atoi(argv[3]) : omp_get_num_procs();
  if(threads <= 0) {
    //omp_get_num_procs() gets the number of available processors on your system
    threads = omp_get_num_procs();
  }
  Canvas c(100, 100, 500, 500, "Threading");
  c.start();
  drawTutorial(c);
  c.wait();
}

~~~

We just added support for three command-line arguments: the width and height of the Canvas, and the number of threads to use in rendering. We added checks to make sure that they were valid arguments, and then we used the first two as the width and height of the Canvas. 

But....we didn't use the third one, number of threads to use in rendering. 

That's because we didn't pass it as a parameter to our ```drawTutorial()``` function.

You see, the reason why we made our ```drawTutorial()``` function instead of a drawing loop was so that way we could pass the number of threads to use in rendering to a function which would handle the drawing for us. Remember, a drawing loop is used for animations. This function is only being used to render something onto the Canvas. It is not being used to animate things. 

For now, let's edit ```drawTutorial()``` so that it takes in the number of threads to use in rendering:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

void drawTutorial(Canvas & can, int numberOfThreads) {
  //Store width and height of screen for ease of use
  const unsigned int WIDTH = can.getWindowWidth(), HEIGHT = can.getWindowHeight();
  //Parallel block
  #pragma omp parallel num_threads(numberOfThreads)
  {
    //Current thread id & number of threads
    float tid = omp_get_thread_num(), nthreads = omp_get_num_threads();
    //Where does the current thread start rendering?
    unsigned bstart = tid*(WIDTH / nthreads);
    //Where does it end?
    unsigned bend = (tid==nthreads) ? WIDTH - 1 : bstart + WIDTH / nthreads;
    //Give it a color
    ColorFloat color = Colors::highContrastColor(tid);
    //Color the pixels
    for (unsigned i = bstart; i <= bend; i++) {
      for (unsigned int j = 0; j <= HEIGHT; j++) {
        can.drawPoint(i, j, color);
      }
    }
  }
}

//Adding command-line argument support...
int main(int argc, char * argv[]) {
  int width = (argc > 1) ? atoi(argv[1]) : 700;
  int height = (argc > 2) ? atoi(argv[2]) : 800;
  if(width <= 0 || height <= 0) {
    width = height = 900;
  }
  //Threads...
  int threads = (argc > 3) ? atoi(argv[3]) : omp_get_num_procs();
  if(threads <= 0) {
    threads = omp_get_num_procs();
  }
  Canvas c(100, 100, 500, 500, "Threading");
  c.start();
  drawTutorial(c, threads);
  c.wait();
}

~~~

Compile and run the program, passing these command-line arguments: 700, 700, 8. There should now be 8 differently colored sections of the Canvas!

Notice how in the ```drawTutorial()``` function we added the parameter, ```int numberOfThreads```, and then we used that parameter in the ```#pragma``` directive: ```#pragma omp parallel num_threads(numberOfThreads)```? That was so that we could take in the number of threads that was passed via the command-line, and use it in the parallel block during rendering. 

In sum, threading plays a major role in rendering as well as creating and initializing a Canvas. You can pass command-line arguments so that you can change the number of threads to use in rendering as well as create a function that renders a specific drawing for you (with threads). 

That concludes this tutorial!

We hope that you learned much from these tutorial pages and make amazing creations with this library!