**URL: http://\<server\>:\<port\>/\<webapp_name\>/archive/dataset**

**HTTP method: POST**

**Parameters:**
datasetName:
label:
creator:


The method can accept the input parameter of the request in two ways:

1. Submit the parameters as standard html form parameters where the form's enctype can be configured either as "application/x-www-form-urlencoded" or as "multipart/form-data". In case of submitting programmatically and not through a browser ensure the http request includes in as a content type header one of the above.

2. Submit the http request using the content type header with value "application/json" and set the request parameters in a JSON object included in the request body. For example

`{ 
	"datasetName": "mydataset" ,
	"label" : "mylabel",
	"creator" : "chris"
}`

In both cases the system will respond with a JSON object always including a "success" field with boolean value to indicate succefull request processing of errors.
In case of a successful creation the id (URL) of the created diachronic dataset will be returned and the response JSON object will be like

`{ 
	"msg" : "",
	"data" : "http://diachron/resource....",
	"success : true
}`

In case of error the response will be

`{ 
	"msg" : "<error_message>",
	"data" : null,
	"success : false
}`
