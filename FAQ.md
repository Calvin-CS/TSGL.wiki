## FAQ:

**Q:** My program crashes without creating any windows! It gives a "Segmentation fault (core dumped)" error or no error at all.  
**A:** Did you remember to call `glfwInit()` and `glfwTerminate()` at the beginning and end of your program? `glfwInit()` needs to be called before you call `start()` on any `Canvas`s, or you will seg fault.  

