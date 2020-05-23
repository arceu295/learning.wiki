# SPRING MVC
## DispatcherServlet
DispatcherServlet acts as a front controller and provides a single entry point for the application.
It then uses handler mapping adapters to map a request to the Spring MVC controllers.

Controller will return view name.
When DispatcherServlet receives a view name, it consults the ViewResolver to find the right view.
When the right view is found, DispatcherServlet forwards the request along with Model data to the View for rendering like a JSP page.
@ResponseBody

## Spring MVC work flow
1. The client send an HTTP request to a specific URL
2. DispatcherServlet of Spring MVC receives the request
3. It passes the request to a specific controller depending on the URL requested
4. Controller returns a view name and model to DispatcherServlet
5. DispatcherServlet consults view resolver until actual View is determined to render the output
6. DispatcherServlet contacts the chosen view with model data and it renders the output depending on the model data
7. The rendered output is returned to the client as a response

***
## To be continued
...