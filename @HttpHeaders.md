**@HttpHeaders** maps all http-header fields and their values to a parameter in the format:

    field1: value1
    field2: value2
    field3: value3
    ...

### Examples
```java
@GET
public String method1(@HttpHeaders String headers)
{
    return headers;
}
```
To call the function you may use curl like:

`curl --header "field1:value1" --header "field2:value2" --header "field3:value3" http://localhost:8080/$serviceName$/method1`