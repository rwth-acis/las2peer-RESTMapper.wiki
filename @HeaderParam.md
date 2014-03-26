**@HeaderParam** maps the value of a header field to parameter.
It requires two fields: a **name** (which header field) and a **defaultValue** (if header field does not exist).

### Examples
```java
@GET
public String method1(@HeaderParam(name="User-Agent",defaultValue = "") String agent)
{
    return agent;
}
```