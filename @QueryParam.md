**@QueryParam** maps query parameters to method parameters. Query parameters are appended to the URI and usually look like:
`?name=hans&job=admin&age=33`

The annotation requires two fields: a **name** (which header field) and a **defaultValue** (if header field does not exist). Especially since query parameters are optional in a request, you should provide a reasonable default value.

### Examples
```java
@PUT
public String method1(@QueryParam(name="age",defaultValue = "80") int age, @QueryParam(name="job",defaultValue = "unemployed") String job)
{
    return job;
}
```
To call the function you may use curl like:

`curl -X PUT -d age=60 -d job=ceo http://localhost:8080/$serviceName$/method1`