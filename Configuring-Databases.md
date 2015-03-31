<h3>How to specify which database it will connect to?</h3>
<li>Entity Framework will default to LocalDB</li>
<li>LocalDB is a lightweight version of the SQL Server Express Database Engine</li>

<h3>Add string to point towards MovieDB</h3>
<add name="MovieDBContext" 
   connectionString="Data Source=(LocalDB)\v11.0;AttachDbFilename=|DataDirectory|\Movies.mdf;Integrated Security=True" 
   providerName="System.Data.SqlClient" />

<h3>Questions</h3>
1. By adding the string and including "<add name="MovieDBContext" you are pointing towards the "MovieDB" database
2. Connection strings are stored in the Web.config file
3. "MovieDBContext"


One question you might ask, though, is how to specify which database it will connect to. You don't actually have to specify which database to use,  Entity Framework will default to using  LocalDB. In this section we'll explicitly add  a connection string in the Web.config file of the application.