Welcome to Image Coder, an easy-to-use sandbox for programmatic pixel-based image manipulation! The main idea of Image Coder is that you write a snippet of Java code and apply it directly to an image.

Quick start: The application [[Launcher|https://mekong.rmit.edu.vn/~v00132/imagecoder/]] | Example [[code snippets|Examples]]

The original purpose of this project was studying dynamic binary re-compilation and the Javassist bytecode library, but once that was completed (that didn't take very long) I decided to extend the original proof-of-concept to a simple sandbox that helps students to play around with pixel-based image manipulation using Java code, and study graphics-related concepts. 

The result, now it is usable for students, is pretty cool. Writing simple loops and using simple get and set functions, you can access and manipulate pixels. It is easy to implement simple effects such as blurring, flipping, grey-scaling, etc. With just a little bit more effort you can implement edge detection, red-eye reduction and more advanced functions as well.

Image manipulation only requires the actual code to manipulate the image; no boilerplate code, initialization, loading, error handling, etc is required. The sandbox provides helper methods to get a pixel's components (R, G, B), image width and height, set a pixel's color, etc, etc. The functions have built-in bounds checking so you won't have to worry about crashing the program due to accessing pixels outside the image. The sandbox has a progress bar which you can program to fill up when the code is applied to an image.

The coursework that included programmatic image manipulation isn't used anymore (ironically because it was too cumbersome to use), so the work on Image Coder is basically a hobby. After a few evenings of work, I decided to "complete" the sandbox and release it as my first opensource project. Whenever I feel like it I intend to extend it with more features. The goal however remains to provide a sandbox for image manipulation using Java code.

If you want to contribute, feel free. If you have cool snippets of code to contribute, please do.

The sandbox uses Javassist, TableLayout, and Robocode's text editor component with syntax highlighting.