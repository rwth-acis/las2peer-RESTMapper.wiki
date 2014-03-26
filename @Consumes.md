**@Consumes** is used to specify which MIME-Types of a POST request a method accepts.
One can specify different methods to handle different formats, e.g. a method can handle _"text/plain"_ and another _"text/cvs"_.
Wildcards like _"video/*"_ can also be used for generalization.

If used as a class annotation, **@Consumes** provides a default value for all methods of this class, which lack a **@Consumes** annotation.

### Examples

    @POST
    @Consumes({"audio/ogg","audio/mpeg"})
    public String method1(@ContentParam String content)
    {
        return content;
    }

    @POST
    @Consumes("video/*")
    public int method2(@ContentParam String content)
    {
        return content;
    }