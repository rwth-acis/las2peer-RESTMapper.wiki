**@Path** defines the URI path a method is mapped to. If you send a request to `http://www.myserver.com:8546/users/frank43/lastOrder` the last part of the URI (`users/frank43/lastOrder`) is used as the path to identify the correct method. 

Paths can contain variables, which can be used as method parameters. A variable is noted inside braces {}.
To use a variable from a path as a method parameter, use the **[@PathParam](https://github.com/rwth-acis/LAS2peer-RESTMapper/wiki/@PathParam)** annotation.

You can have multiple methods with the same path, but you should differentiate them using additional [method annotations](https://github.com/rwth-acis/LAS2peer-RESTMapper/wiki/Annotations#method-annotations)

If used as a class annotation, **@Path** provides a prefix value for all methods of this class.
The final path results in a concatenation of the class annotation and the method annotation.
If the method annotation is missing, only the class annotation is used for the path.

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