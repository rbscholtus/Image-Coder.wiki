Welcome to the Image-Coder wiki!

This project started in September 2010. The original purpose was studying dynamic binary re-compilation and the Javassist bytecode library, but once that was completed (that didn't take very long) I decided to extend the original proof-of-concept to a simple sandbox that helps students to play around with pixel-based image manipulation using Java code, and study graphics-related concepts. The main idea is that you write a snippet of Java code that is compiled and applied to an image.

The result, now it is usable for students, is pretty cool. Writing simple loops and using simple get and set functions, you can access pixels. It is easy to implement simple effects such as blurring, flipping, grey-scaling, etc. With just a little bit more effort you can implement edge detection, red-eye reduction and more advanced functions as well.

Image manipulation only requires the Java code to manipulate the image. The sandbox provides helper methods to get a pixel's components (R, G, B), image width and height, set a pixel's color, et cetera, et cetera. The functions have built-in bounds checking so you won't have to worry about crashing the program due to accessing pixels outside the image. No boilerplate code or error handling is required.The sandbox has a progress bar which you can program to fill up when the code is applied to an image.

The coursework that included programmatic image manipulation isn't used anymore (ironically because it was too cumbersome to use), so I decided to "complete" the sandbox and release it as my first opensource project. Whenever I feel like it I intend to extend it with more features. The goal however remains to provide a sandbox for image manipulation using Java code.

If you want to contribute, feel free. If you have cool snippets of code to contribute, please do.

The sandbox uses Javassist, TableLayout, and Robocode's text editor component with syntax highlighting.