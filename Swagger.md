# Generating Swagger 
RESTMapper supports the automatic generation of [Swagger](https://helloreverb.com/developers/swagger) resource listings and API declarations during runtime with means of introspecting annotations. Both of these methods take into account the regular annotations defined by RESTMapper and a set of extended annotations required by Swagger.

* **_RESTMapper.getSwaggerResourceListing(Class c)_**: returns a Swagger 1.2 resource listing for a given class _c_. Class _c_ must be annotated with `@ApiInfo` and should be annotated with `@Version`. For any (top-level) resource to be listed, one corresponding method must be annotated with `@Path` and `@ResourceListApi`.
* **_RESTMapper.getSwaggerApiDeclaration(Class c, String tlr, String epUrl)_**: returns a Swagger 1.2 API declaration for a given class _c_ and a specific top level resource _tlr_ under the endpoint with `epUrl`. Class _c_ must contain at least one method in the direct or sub-context of _tlr_, given its `@Path` annotation. Corresponding methods must be annotated with `@Path`,`@Summary` and a HTTP method with `@GET`,`@PUT`,`@POST` or `@DELETE` to be included. The method should also be annotated with `@Notes`,`@Produces`, `@Consumes` and `@ApiResponses` with contained `@ApiResponse` elements, if appropriate.

Typical use case is the provision of Swagger resource listings and API declarations for RESTful las2peer services as described in this [tutorial](https://github.com/rwth-acis/LAS2peer-Template-Project/wiki/How-to-swagger). 

## Swagger Annotations

Most of the annotations required for Swagger document generation are defined in regular RESTMapper annotations anyways, since they are required for proper routing to las2peer service invocation. Developers only have to provide an extended set of class and method annotations in their service code. Each of these annotations is described in the following.

A fully annotated example class is available [here](https://github.com/rwth-acis/LAS2peer-RESTMapper/blob/master/src/test/java/i5/las2peer/restMapper/SurveyService.java).

### Class Annotations

#### _@ApiInfo_
A set of API metadata. **_(required)_**

Example:

```
@ApiInfo(
  title="MobSOS Surveys",
  description="A simple RESTful service for item management.",
  termsOfServiceUrl="http://items.io/tos",
  contact="adam@items.io",
  license="MIT",
  licenseUrl="https://items.io/license"
)
```

### Method Annotations

#### _@Summary_ 
A short summary of the method. **_(required)_**

Example:

```@Summary("creates a new item.")```

#### _@Notes_
Implementation notes on the method.

Example:

```
@Notes("query parameter is case sensitive.")
```
#### _@ApiResponses_
A list of possible API responses. Each response, given by its HTTP status and a short description, is wrapped in an `@ApiResponse` annotation.

Example:

```
@ApiResponses(value={
  @ApiResponse(code = 201, message = "Item created successfully."),
  @ApiResponse(code = 400, message = "Item data invalid."),
  @ApiResponse(code = 401, message = "Item creation requires authentication."),
  @ApiResponse(code = 409, message = "Item already exists.")
})
```

#### _@ResourceListApi_
Marks an API resource for listing in Swagger resource listing.

Example: 

```
@Path("/items")
@ResourceListApi(description = "Manage items")
```