# SPRING MVC
## DispatcherServlet
DispatcherServlet acts as a front controller and provides a single entry point for the application.
It then uses handler mapping adapters to map a request to the Spring MVC controllers.

Controller will return view name.
When DispatcherServlet receives a view name, it consults the ViewResolver to find the right view.
When the right view is found, DispatcherServlet forwards the request along with Model data to the View for rendering like a JSP page.
@ResponseBody

## Spring MVC work flow
![Spring MVC working flow](https://codenuclear.com/wp-content/uploads/2017/08/Spring_Flow.jpg)
1. The client send an HTTP request to a specific URL
2. DispatcherServlet of Spring MVC receives the request
3. DispatcherServlet will take the help of HandlerMapping and get to know the Controller class name
4. Request transferred to corresponding controller, and then controller will process and returns ModelAndView object (contains Model data and View name) back to DispatcherServlet
5. DispatcherServlet sends view name to ViewResolver to get the view page
6. DispatcherServlet will pass the Model object to the View page to display the result
7. The rendered output is returned to the client as a response

Refer this: https://codenuclear.com/spring-mvc-flow-with-example
***
## To be continued
...