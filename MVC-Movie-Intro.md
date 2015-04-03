Welcome to the MvcMovie wiki!
Exploring how the Web App-MVC work Notes:
1. After starting the MvcMovie MVC program and I ran the program using IE browser.
*because its a Web app it runs in browser.
*The Web Site is currently running with ISS on local machine only, not publish to public.



Questions To Answer On Wiki:
1. The Index():ActionResult is called from the HomeController Class.
2. My Localhost port is :60457
3."About" link calls: About():ActionResults  "Contact" calls Contact():ActionResult

Part 2.Added a new controller call Helloworld Controller:
1.Default route is set to HomeController, index method action and id = UrlParameter.Optional
**HelloWorld(controller)/Welcome(action name) / id=?subject=playtime&Time=330(url inputs to parameters values)
2. Default Controller is HomeController and Index()
3.query strings andRoute data.. Query in url and from within the route data. I am thinking using route data to dynamically change the input parameters from with in the app.

Part 3. Adding a view:
1.What is a Shared view?-Like a master page or common views to display throughout website.The shared view I am using in my Application is _Layout.
2.ViewBag, gets a view containter.
3.@Html directive, is object that helps render html page of content code, Get and set elements. The "ActionLink" creates a "text" link on the page, but also calls/point to a method in the named controller.

Part 4. Adding Model:
1.DBContext<Movie>, gets,store and updates database objects.
2. {get;set;} gets and sets properties of the class objects.

Part 5. Adding Database connection:
1.  linking the connection string settings to the DB location.
2.Inside the webconfig file in Solution Explorer.
3.The format is Name=" " "Data Source=" ";Security settings and providerName=" ".

Part 6. Scaffolding Controllers:
1.The View ()'s handle the field validation on the front end.
2. IEnumerable< model.Movie> and repeats for displaying items in the Model/DB using @foreach.
3. App_Data folder; dbo.Movies in the MvcMovieContext/tables.

Part 7:
1.Http verb used to load the Edit form is GetPost.
2.Http verb used to store updates is Post.
3. @model MvcMovie.Models.Movie -->Lets view know that the model is type Movie
   @Html.HiddenFor(model => model.ID)-->Looks for ID as a index reference that is hidden 
   @Html.LabelFor(model => model.Title)-->is creating and Assigning text string to label
   @Html.EditorFor(model => model.Title)-->is creating a input field for Property name Title.

Part 8:
1. The Search function is using a Get. Not only because the function is defaulted with Get, but because its only displaying and not modifying.
2. The controller dynamically adds the search query to the url string for you.
3. The filter button is connected to ActionResult index method the function includes an if statement the looks at the searchbox for text and acts accordingly.

Part 9:
1. The seed method in the Configurations.cs file creates the Initial table and scaffolding.
2. Having dup records can effect the storage size, effect some reports and poor design. Dup records could exist when there is a remake of a movie title, but the year would be different.
3.add-migration and update-database command in the Package Manager Console window.

Part 10:
1. DataAnnotations provides a built-in set of validation attributes.
2.EntityValidationErrors from the movies property is not valid.
3.@Html.ValidationMessageFor

Part 11:
1. If the movie is not available/found the method HttpNotFound()is called and displays "HTTP Error 404.0 - Not Found---The resource you are looking for has been removed, had its name changed, or is temporarily unavailable.
2.with the [httpPost, ActionName("Delete")] attribute; takes the ActionResult delete method and overloads it redirecting to the DeletecConfirm method where the ActionResults/ button actually deletes the record.
3. By using the http attribute and setting the ActionName to point or assign the Url name.

Feedback:
Looks good! 
Thanks Bill