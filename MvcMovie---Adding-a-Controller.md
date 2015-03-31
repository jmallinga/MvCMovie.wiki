<h3>Adding a controller</h3>

<li>MVC stands for <i>model-view-controller</i></li>

<li>After adding code the default became <b>BOLDED</b></li>
<li>ASP.NET MVC uses different controller classes (and different action methods) depending on the incoming URL.</li>
<li>MVC uses /[Controller]/[ActionName]/[Parameters] to determine what code to invoke.</li>
<li>In this example "HelloWorld" is the Controller</li>
<li>I proved the controller by changing the syntax to "WorldHello".</li>
<li>I attempted to modify the example to pass information to the action name from the URL.</li> 
<li>Finally I was able to have information pass from the URL into the parameters via a string. </li>
<li>"it's more typical to pass in parameters as route data (like we did with ID above) than passing them as query strings. You could also  add a route to pass both the name and numtimes in parameters as route data in the URL. In the App_Start\RouteConfig.cs file, add the "Hello" route:</li>


 
