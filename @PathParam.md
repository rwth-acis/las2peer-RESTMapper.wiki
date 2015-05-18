**@PathParam** maps variables from the URI path to parameters.
In [@Path](https://github.com/rwth-acis/LAS2peer-RESTMapper/wiki/@Path) variables can be marked using braces {}. If the RESTMapper processes a request, the specified parts of the given URI are extracted and used as parameters.

### Examples
```java
@GET
@Path("users/{id}/orders/months/{month}")
public String method1(@PathParam("id") String id, @PathParam("month") int month)
{
    String result="";
    if(month==2)
    {
        result="user "+id+" ordered 0 books in march";
    }   
    return result;
}
```

To call the function you may use curl like:

`curl http://localhost:8080/$serviceName$/users/123456/orders/months/2`