As a service developer you have basically two ways of specifying a mapping for REST requests:

1. Use [Annotations](https://github.com/rwth-acis/LAS2peer-RESTMapper/wiki/Annotations)
2. Create a [XML](https://github.com/rwth-acis/LAS2peer-RESTMapper/wiki/XML) file manually

When using annotations it automatically creates a XML file representation internally (the output is not stored as a file on the disk). Annotations are the preferred way to create mappings, since it should be easier to read and there is less to write and adapt. Moreover it is more tightly connected to the actual service code, making it easier to manage and less error prone.

But there might be cases, where manual XML creation is necessary. For example if you have a 3rd party library, without access to the source code and want to use parts of it for a REST service.

To create an XML from the annotated code, use the static method **getMethodsAsXML** it expects the class of your service and returns the resulting XML file.

If you have manually created XML files, you can import them using **readAllXMLFromDir** where you have to specify a directory containing your XML files. The method returns an array of XML files, which can be merged into one single XML using **mergeXMLs**.

To create the actual mapping from the XML, use **getMappingTree**. It creates a tree structure from all path information and stores matching methods together with all needed meta-data. This tree is later used on the server to [invoke methods](https://github.com/rwth-acis/LAS2peer-RESTMapper/wiki/Invoke-Methods).

It is recommended to test your service XML using the provided [debugging](https://github.com/rwth-acis/LAS2peer-RESTMapper/wiki/Debugging) tools, before testing it on the server

