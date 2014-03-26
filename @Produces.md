**@Produces** specifies the return MIME-type of a method.
The RESTMapper uses the [Accept](http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html) header of the request to find the most suitable method (quality values and precedence are considered). 

If used as a class annotation, **@Produces** provides a default value for all methods of this class, which lack a **@Produces** annotation.

### Examples
```java
@GET
@Produces("audio/mpeg")
public String method1()
{
    return "tadadum";
}
```