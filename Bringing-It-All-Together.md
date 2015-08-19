***STILL A WORK IN PROGRESS***

***Linux/Mac users:*** Follow the steps from the previous tutorials. Name the folder "Tutorial9" and the file "thread.cpp". Replace "program" in the "TARGET" line of the Makefile with "thread".

***Windows users:*** Follow the steps from the previous tutorials. Name the Solution folder "Tutorial9" and the Visual Studio project "Threads". After adding the Property sheet, name the .cpp file "thread.cpp".

***All three platforms:*** Follow the steps in the [[Building Programs]] page on how to compile and run the program (Linux/Mac users, this is a single-file program). 

End of the line, folks.

We've seen how TSGL draws shapes, handles colors, text, I/O events, and command-line arguments.

Now...how exactly does threading come into play in this library?

I mean, TSGL stands for "Thread-Safe Graphics Library."

Where is the threading?

***Get each pixel from a Canvas, change it a different color based off of the thread's ID. Use command-line arguments for the number of threads and the width and height of the Canvas. Use I/O for the clearing of the Canvas to a different color and the drawing of a shape with text in the center ("That's all, folks!"). The drawing loop will change the pixels a different color.***