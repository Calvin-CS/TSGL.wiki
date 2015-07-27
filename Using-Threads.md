***STILL A WORK IN PROGRESS***

-Insert pun about threads here-

Now that we have most of the basics covered for drawing onto a Canvas, its time to learn how exactly threads come into play.

In essence, threading involves taking pieces of the code and having multiple threads work on it simultaneously. 

In here, it involves taking a drawing and having threads work pieces of it.

How does that work?

Create a file and name it threads.cpp.

Let's look at a very basic example:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 500, "Threading Example", FRAME);
  c.start();
  c.wait();
}
~~~

Compile and run. A blank gray screen should appear.

Now, how exactly do threads come into play here? 

It's actually rather simple. 

We use calls to various OMP library functions which allow us to threadify and draw things on a Canvas.

Pay close attention to this code segment:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 500, "Threading Example", FRAME);
  c.start();
  const int THREADS = 8;
#pragma omp parallel num_threads(THREADS) 
  {
  int nthreads = omp_get_num_threads();
  for(unsigned i = 0; i <= nthreads; ++i) {
    int id = omp_get_thread_num();
    ColorFloat color = Colors::
  }
  }
  c.wait();
}
~~~
