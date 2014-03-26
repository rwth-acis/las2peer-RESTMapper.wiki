**HttpResponse** is a return Type, which can be used to manipulate response headers, set a response code and a response value (return value).

The constructor expects the response value as a string and optionally the response code.
If no response code is provided, 200 is used as a default.
Header values can be set using `setHeader(field,value)`.
Tu specify the **Content-Type** you should use the [@Produces](https://github.com/rwth-acis/LAS2peer-RESTMapper/wiki/@Produces) annotation.

### Examples
```java
@GET
public HttpResponse method1()
{
    HttpResponse response=new HttpResponse("",200);
    response.setHeader("myheader1","myHeaderValue1");
    response.setHeader("myheader1","myHeaderValue2");
    return response;
}
```