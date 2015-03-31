<h3>Objective

<li>Add classes for managing movies in a database, these classes will be the "model" of the MVC app.</li>
<li>Utilize Entity Framework to define and work with these model classes.
<li>Entity Framework uses a development paradigm called Code First (allows you to create model objects by writing simple classes.)
<li>These are also known as POCO classes, from "plain-old CLR objects.

<h3>Created Model</h3>
<li>The Movie class will represent movies in a database. 
<li>Each Movie will correspond to a row within a database table.</li>
<li>Each property of the Movie class will map to a column in the table.</li>

<h3>Added "MovieDBContext" class</h3>
<li>Represents the Entity Framework movie database context</li>
<li>Handles fetching, storing, and updating Movie class instances in a database</li>
<li>The MovieDBContext derives from the DbContext base class provided by the Entity Framework.</li>

<h3>Added statement "using System.Data.Entity;"</h3>
<li>Facilitates reference to "DbContext" and "DbSet"</li>
<li>Cleaned up and organized unused usings</li>

<h3>
Questions:</h3>
<ol>What is a DBContext<Movie>? (use the C# names "generics" and "collection".)</ol>
<li>???????Enter later??????????

<ol>What is the {get; set} snyntax and what does it do?</ol>
<li>{get; set;} is an auto property that is shorthand for the following: 
{
    get
    {
        return this.name;
    }
    set
    {
        this.name = value;
    }
}</li>






