**@PUT** is a http-method annotation. It specifies to which http-method the annotated method is mapped.

### Examples
```java
@PUT
public boolean method1()
{
    return true;
}
```
To call the function you may use curl like:

`curl -X PUT -d arg=val -d arg2=val2 localhost:8080/$serviceName$/method1`