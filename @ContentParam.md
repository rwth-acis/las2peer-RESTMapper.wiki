**@ContentParam** specifies the parameter to contain the body of a POST request.
The content of the body is processed inside the method (no pre-processing).
You can use [@Consumes](https://github.com/rwth-acis/LAS2peer-RESTMapper/wiki/@Consumes) to specify which MIME-types the method accepts.

### Examples
```java
@POST
@Consumes({"audio/ogg","audio/mpeg"})
public String method1(@ContentParam String content)
{
    return content;
}
```
To call the function you may use curl like:

`curl --data "content=Hello World!" localhost:8080/$serviceName$/method1`