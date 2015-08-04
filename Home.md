Welcome to the 7_30_15_BookServices_WebAPI wiki!

Unit 3 Lab 2

1. What are the names of your controller methods?
 AuthorsController.cs
 BooksControllers.cs

2. How many tables will your database contain?
 Two, Authors & Books

3. What model types did you create, and what do they store?
 Author stores Id & name
 Book stores Id, Title, Year, Price, Genre, AuthorId & Author

Unit 3 Lab 3 Seed the Database

1.) What class handles seeding the database?
  In the Migrations folder the Configuration.cs 

2.)What method do you use to add initial data?
  Seed()

3.)How do you make sure you don't have the data twice
  AddOrUpdate() method checks to see if we already have the data. 

Unit 3 Lab 4 Seeding the Database

1.)Describe how you display SQL queries in the debug console.

  Adding this code: this.Database.Log = s => System.Diagnostics.Debug.WriteLine(s); SQL query will display in the      debug window, when you access through the URL in the browser

2.)What method controls if related entities are loaded?

  Include()

3.)What Columns are used to create relationships between tables

  Author ID

4.)How does Entity Framework map key relationships? What are the Model object properties?

5.) What problems are caused by Circular References?
   A circular reference is a series of references where the last object references the first, resulting in a    closed loop.

Unit 3 Lab 5 Seeding the Database

1.)What does a select statement do?
 A select statement is the first part of an SQL or LINQ query, where something from a table will be selected either a single value or rows of information. (Example Select * from Invoices) This selects all the rows in the invoice table and returns them.

2.)What does the Reference() method do?

3.)What does the Include() method do?

Unit 3 Lab 6 Intro to Javascript

1.)What does install-Package do?
 It is used to install the knockout.js library into the project. It is done in the Package Console manager.

2.)What is Knockout.js
In Knockout, the observable class enables data-binding. When the contents of an observable change, the observable notifies all of the data-bound controls, so they can update themselves. 

3.) What is a view model?
  The view model is a JavaScript object that holds the models. The view model is a code abstraction of the UI. It   has no knowledge of the HTML representation. Instead, it represents abstract features of the view, such as "a list of books"

Unit 3 Lab 7 View Model Creation

1.) What attribute makes a one way data binding?
data-bind=
2.) What attribute creates a list of elements
<ul class="list-unstyled" data-bind="foreach: books">

3.)What URL does the JavaScript use to load the data from the server? What method is called in your server code?
