**@DefaultValue** gives a method parameter a default value, if none is provided by the method call.
This is for example useful, if a method has more parameters, than needed for the RESTful API. 

### Examples
```java
@GET
public int method1(@DefaultValue("1200") int number)
{
    return number*number;
}
```
To call the function you may use curl like:

`curl http://localhost:8080/$serviceName$/method1`