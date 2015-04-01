<h3>Examining the Edit Methods and Edit View
<li>First we will alter the release date for aesthetics.</li>
<li>The Display attribute controls what is displayed for the name of a field ("Release Date" vs "ReleaseDate").</li> <li>The DataType attribute specifies the type of the data.</li>
<li>The DisplayFormat attribute is needed for a bug in the Chrome browser that renders date formats incorrectly.</li>
<li>when you point on any of the links (edit, details or delete) you will see path in the lower left of the page</li>
<li>the edit link was created by the Html.ActionLink method in the Views\Movies\Index.cshtml view.</li>


<h3>Questiond
<ol>HttpGetEdit is used to load the Edit form</ol>
<ol>HttpPost is used to store updates to the MoviesCollectionDB</ol>
<ol>@model, @using, @HTML, @*Genre
 