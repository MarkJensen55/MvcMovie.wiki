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


**Adding a Model**

Added a movie class with the expected properties.  The MovieDBContext class will be used to map the instances of movie into rows in a database (YEA - databases are something I'm familiar with!).  Looks like the DBSet class is a collection of rows from the database - much like the collection of students we put into our class list.  The get & set syntax allows other code to change the properties of an instance of this class using the item.property notation.

**Configure DataBase**

The DbContext class uses the connection string in the Web.config file that has the same name as the database name in the class to locate the database.


**Scaffolding Controllers**


In the moviesController the create function runs ModelState.isvalid which checks the the entries.

the @foreach razor directive loops thru each item in the list

my data is in the mvcmovie/mvcmovie/app_data folder


**Understanding Scaffolding Controllers**

The browser sends the get verb to load the edit form and sends a post to do the update

Razor directives:

the Html.Action link inserts a link

the html.EditorFor link creates an input field

the Html.LabelFor link displays the field name or heading

the Html.HiddenFor link puts the data to the browser so that it can be returned on the post operation but doesn't display it. 

**Adding Search**

The search function uses a get request because we aren't changing anything in the database.

The controller filters the results by using a query to select specific items from the database.

the controller doesn't filter the results if the search string parameter or genre parameters are blank

**Migrations and Seeding**

The seed method in the configuration class creates initial values in the database.

Adding records each time the seed method runs could result in duplicates.  There could be records in the database when you are updating production systems.

The up and down methods roll migrate your database definition forward and backward.