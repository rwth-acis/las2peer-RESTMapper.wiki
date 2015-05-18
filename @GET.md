**@GET** is a http-method annotation. It specifies to which http-method the annotated method is mapped.

### Examples
```java
@GET
public boolean method1()
{
    return true;
}
```
To call the function you may use curl like:

`curl http://localhost:8080/$serviceName$/method1`