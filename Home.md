Welcome to the MvcMovie wiki!

created the project & ran  url in browser says port 54201

Guessed HomeController was the initial controller.  Set a breakpoint & found that Index method in HomeController class ran.

The about and contact methods in the HomeController class run when their respective buttons are pressed.

**Adding a controller**

The default route defines what controller, and method will be used if you don't specifically define them.
The defaults in our example are Home Controller, and index method.
You can define params either with query strings or by putting them in the location

**Adding a View**

A shared view can be used across many pages in a project.  We are using the shared view _Layout.cshtml
A viewbag is an object that you can toss anything into. 
An action link maps the parameters to hyper links & passes parms using the location method
