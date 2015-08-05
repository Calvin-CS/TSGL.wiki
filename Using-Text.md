***STILL A WORK IN PROGRESS***

Quit texting and pay attention to this tutorial!

Placing text on a Canvas is pretty straight forward. It essentially requires a font file for the rendered text, and the Canvas method: drawText.

Start off by creating a new folder and name it "Tutorial2". Then, create a file inside of that folder and name it "text.cpp". (Linux/Mac users: Don't forget to include the Makefile and rename the TARGET variable to "text"!).

Let's start by creating a Canvas object and initializing it:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 500, "Texture example");
  c.start();
  c.wait();
}

~~~

Alright, now let's add some text!

What should we say? What message should we broadcast to the world?

How about "Hello, World!"?

Perfect. Now, let's set our font. For the purposes of this tutorial, we have a font file already inside of our folder, "FreeMono.ttf".

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 500, "Texture example");
  c.start();
  c.setFont("FreeMono.ttf");
  c.drawText("Hello, World!", 150, 250, 30);
  c.wait();
}

~~~

c.setFont() sets the font of the text to draw. (*NOTE:* If you ever want to draw text, make sure you set the font first! See the freetype folder located in the assets folder of the TSGL source code for available fonts.).

c.drawText() draws text to the Canvas with the top left part of the text starting at (50, 150) and then it is drawn 20 pixels wide in black (BLACK is a TSGL color constant. There are multiple color constants available such as RED, BLUE, ORANGE, and so on. We will take a look at these later.).

Hyperlink to next page: [[Using Colors]].