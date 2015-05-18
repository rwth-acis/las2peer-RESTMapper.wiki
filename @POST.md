**@POST** is a http-method annotation. It specifies to which http-method the annotated method is mapped.

### Examples
```java
@POST
public boolean method1()
{
    return true;
}
```
To call the function you may use curl like:

`curl --data "value=test" http://localhost:8080/$serviceName$/method1`