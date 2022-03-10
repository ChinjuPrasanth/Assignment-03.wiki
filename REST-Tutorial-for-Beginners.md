# REST Tutorial for Beginners!

# Table of Contents
[1. Introduction to REST API](#Introduction-to-REST-API)

[2. RESTful Systems](#RESTful-Systems)

[3. REST API Requests](#REST-API-Requests)

[4. Resources](#Resources)

[5. HTTP Methods](#HTTP-Methods)

[6. Query Parameters](#Query-Parameters)

[7. Headers](#Headers)

[8. Authentication and Authorization](#Authentication-and-Authorization)

[9. Responses](#Responses)

# Introduction to REST API

1. Representational State Transfer (REST) is an architectural style that defines a set of restrictions that must be used to create web services. The REST API is a simple and flexible way to access web services without any processing.
1. REST technology is generally preferred over more robust Simple Object Access Protocol (SOAP) technology because REST uses less bandwidth and is simpler and more flexible for Internet use.
 1. It is used to retrieve or provide certain information from a web service. All communications via the REST API use HTTP request only.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/rest-api-model-1.png)

## History of REST API

Here is the historical timeline of the REST APIs:

1. Before the break: Developers used SOAP to integrate APIs into an XML document handwriting using Remote Procedure Call (RPC). The developers will then specify the endpoint and post their SOAP envelope to that endpoint.

1. 2000: A group of developers, including Roy Fielding, decided to create a standard so that one server could talk to another server. He defined the restrictions for REST APIs. Because these rules are universal, it is easy for developers to integrate the required software.

1. 2002: In 2002, eBay developed its REST API, expanding its market reach to any site where its API was accessible. As a result, another e-commerce giant, Amazon, announced their API in 2002.

1. 2004-2006: In 2004, Flickr launched its RESTful API, enabling bloggers to easily embed images into their sites and their social media feeds. Then, two years later, Facebook and Twitter released their APIs.

1. 2006-present: Today, RESTful APIs are fully adopted by developers - they are used to add functionality to their websites and applications. Postman simplifies the process of building an API and makes collaborations more efficient so you can quickly create APIs.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/Archircture%20of%20rest.jpg)

[Back to top](#Introduction-to-REST-API)

## Uses of REST API

* REST is useful in cloud applications. 
* If something fails, the stateless components can be rearranged freely and they can be scaled to accommodate load changes. Because, any request can lead to any context of an element; Nothing to remember in the next transaction can be saved. 
* It makes REST desirable for web use. The RESTful model is also helpful for cloud services because linking to a service via an API controls how the URL is decoded.
*  It is almost certain that cloud computing and micro services will design the RESTful API in the future.

## Working of REST API

1. Sends a request from client to server in the form of a web URL as an HTTP GET or POST or PUT or DELETE request. 
1. After that, a response is returned from the server in the form of a resource, which can be anything like HTML, XML, image or JSON. 
1. But now JSON is the most popular format used in web services.

![Working of REST API](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/Working%20of%20REST.jpg)

_Let us understand some key terms of RESTful API's:_

# **RESTful Systems**

1. REST stands for Representative State Transfer and API stands for Application Program Interface. 
1. REST is a software architectural style that defines a set of rules that must be used to create web services. 
1. Web services that follow the REST architectural style are called **RESTful web services**. 
1. It allows systems that request access and management of web resources using unified and predetermined rules. 
1. Interference on REST-based systems is done through the Internet's** Hypertext Transfer Protocol (HTTP)**.

A rest system includes:

1. Client requesting resources.
1. Server with resources.

It is important to create REST APIs that meet industry standards, which facilitates development and increases client adoption.

[Back to top](#Working-of-REST-API)

**Rules of the REST API:**

There are some rules to keep in mind when creating REST API endpoints.

• REST is resource or name based rather than function or function based. This means that the URI of a REST API should always end in a name.

**Example:** / api / users is a good example, but / api? Type = users is a bad example of creating a REST API.

• HTTP verbs are used to identify activity. Some of the HTTP verbs are - GET, PUT, POST, DELETE, UPDATE, PATCH.
• A web application must organize into user-like resources, and then use HTTP verbs such as GET, PUT, POST, and DELETE to modify those resources.

URL|HTTP Verb|Description
---|---|---
api/users|GET|Get all users
api/users/new|GET|Show form of adding new user
api/users|POST|Add a user
api/users/1|PUT|Update a user with id=1
api/users/1/edit|GET|Show edit form for user with id=1
api/users/1|DELETE|Delete a user with id=1
api/users/1|GET|Get a user with id=1

• Always use plurals in the URL to keep an API URI consistent throughout the application.
• Send the correct HTTP code to indicate a success or error status.

# REST API Requests

1. The RESTful API is the architectural style of an application program interface (API) that uses HTTP requests to access and use data. 
1. That data can be used to obtain, store, post, and delete data types that refer to the reading, updating, creating, and deleting activities related to resources.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/request.png)

**Sign in**

1. The first REST API request in a session must be a sign-in request. 
1. This is a POST request that sends the user credentials in the body of the request. 
1. Because this is a POST request, the request must include the Content-Type header. 
1. To send your the body of the request block as XML or JSON. 

For example, the following shows how you send an XML request block:

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/Request-sign%20in.jpg)

where my-server is the name or IP address of the computer where Tableau Server is installed.

The following example shows a request using JSON by setting the Content-Type to application/json. You can receive the response in JSON or XML by setting the Accept header to application/json or application/xml.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/2.jpg)

**To Get a list of resources**

* To get a list of resources like users, you send a GET request. 
* The request must include an X-Tableau-Auth header with the authentication token that was returned in the Sign In call. 
* There is no request body.

The following examples shows a request that gets a list of users.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/3.jpg)

[Back to top](#REST-API-Requests)

**To Create a new resource**

To create a new resource, such as a new user, you send a POST request. The request must include:

• An X-Tableau-Auth header with the authentication token that was returned in the Sign In call.

• A Content-Type header set to text/xml or application/xml if you are sending an XML block, or set to application/json for a JSON request block.

• A request body with an XML or a JSON block that includes the information for the new resource. 

The XML and JSON block is defined by an XML schema. The information in the request block depends on what type of resource you're creating.

The following example shows a request that creates a new user in an XML request. The response returns the ID of the resource you created.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/4.jpg)

This example shows the same request in JSON.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/5.jpg)

**To Update a resource**

To update an existing resource, you send a PUT request and include the ID of the resource that was returned in POST request. The request must include:

• An X-Tableau-Auth header with the authentication token that was returned in the Sign In call.

• A Content-Type header set to text/xml.

• A request body with an XML or JSON block that includes the changes for the existing resource. The XML or JSON block is defined by an XML schema. 

* The information in the request block depends on the type of resource that you're updating.

The following example shows a request that updates an existing user. The URI includes the ID of the user that was returned from the POST request.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/6.jpg)

This example shows the same request in JSON.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/7.jpg)

[Back to top](#To Create-a-new-resource)

**To Delete a resource**

To remove resource, you send a DELETE request. The request must include an X-Tableau-Auth header with the authentication token that was returned in the Sign In call. There is no request body.

The following example shows a request that deletes an existing user:

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/8.jpg)


**To Publish a resource**

* To publish a resource such as a data source or a workbook, you have two options. You can publish the resource using a single call. 
* In that case, you create a POST request with the content type of multipart/mixed, and you include the resource in the body of the request.
* Another option is to publish the resource in pieces. For that scenario, you initiate a file upload as a POST request, and then send a series of POST requests that each append another piece of the resource. 
* When the resource has been completely uploaded, you make a final POST request to finish the upload.

# Resources

REST Architecture considers all content as a resource. These resources can be text files, Html pages, images, videos or dynamic business data. The REST server provides access to resources and the REST client accesses and modifies resources. Here each source is identified by URI / Global IDs.

**Representation of REST Resources**

1. There are various formats for representing REST resources, such as XML, text-based, and JSON. 
1. But JSON and XML are the two most popular forms of representing resources. 
1. REST does not impose any restrictions on the representation of resources in the REST to any specific format. 
1. It all depends on the choice and need of the project and the developer. Therefore, you can use any format to represent resources in REST. 

The following example is shown in the XML format that shows the user's profile information:

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/Resource%20pic%201.png)

The same example of REST resource is now shown using JSON format:

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/Resource%20pic2.png)

[Back to top](#Resources)

# HTTP Methods

In HTTP, there are five commonly used methods in rest-based architecture:
* POST
* GET
* PUT
* Patch
* Delete  
These are compatible with the Create, Read, Update, and Delete (or CRUD) functions, respectively. There are other commonly used methods such as OPTIONS and HEAD.

![CRUD](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/CRUD-Operations-What-is-REST-API-.png)

**1. GET:** The HTTP GET method is used to read (or retrieve) a representation of a resource. On the secure path, GET provides a representation of XML or JSON and an HTTP response code of 200 (OK). In case of an error, it often returns 404 (not detected) or 400 (bad request).

**1. POST:** POST verb is often used to create new sources. In particular, it is used to create the resources underneath. That is, subject to any other (e.g. parent) resource. When successfully created, return HTTP status 201 and return a location header with link to the newly created resource with 201 HTTP status.
Note: The post is not secure or inactive.

**1. Put:** It is used to update capabilities. However, the PUT can also be used to create a resource if the client chooses instead of the resource ID server. In other words, if the PUT is to a URI containing the value of a non-existent resource ID. On a successful update, return 200 (or 204) if you do not return any content in the body from a PUT. If PUT is used to create, return HTTP Status 201 to successful creation. PUT is not a safe operation, but it is vulnerable.

**1. Patch:**It is used to modify skills. The patch request should contain only changes to the resource, not the full source. This is similar to PUT, but the body contains a set of instructions that describe how to modify a resource that currently resides on the server to create a new version. This means that the patch should not be just a modified part of the body resource, but should be in the patch language of some kind, such as the JSON patch or the XML patch. The patch is not safe or lifeless.

**1. Delete:** A URI is used to delete a recognized source. If successfully deleted, return HTTP status 200 (OK) along with a response body.

**Idempotence: **An idempotent HTTP method is an HTTP method that can be called multiple times without different effects. This method does not matter if you call only once or ten times. The result should be the same. Again, this only applies to the result, not the resource. For example,

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/REST%20methods.jpg)

RESTful web services are very popular because they are lightweight, high-maintenance, and commonly used to create APIs for web-based applications.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/Rest%20methods%20fig.jpg)

# Query Parameters

* API query parameters can be defined as optional key-value pairs that appear after the question mark in the URL. 
* Basically, they are extensions of the URL that help determine specific content or functionality based on the data being delivered. 
* Inquiry parameters are added with a ‘?’ At the end of the URL. 
* The question mark is used to distinguish path and query parameters.

If you want to add multiple query parameters, place a '&' symbol between them, which is called the query string. It can present different types of objects of different lengths such as arrays, strings and numbers.

**Query Parameter Examples**

1. //https://example.com/articles?sort=ASC&page=2

In this URL, there are two query parameters, sort, and page, with ASC and 2 being their values, respectively.

1. http//www.techopedia.com/search.aspx?q=database&ion-all

In the URL above, the bolded values after the ‘?’ are the query parameters, q=database&ion-all (query string).

[Back to top](#HTTP-Methods)

**Use of Query Parameters**

1. There are several cases where the use of investigative parameters is guaranteed. 
1. They can be used to filter criteria, sort criteria, or represent the current page number in a page archive.
1.  Additionally, query parameters can be used in data recovery API requests. 
1. To extend the functionality of the API, they can be switched to different modes.

Operator|Syntax|Sample Request
---|---|---
And|and|?_where=and(eq(value1,shipment)
Equals|eq|?_where=eq(value,shipment)
NOT|not|?_where=not(eq(value,shipment),)
OR|or|?_where=or(eq(value1,shipment),gt(value2,10))
Exists|exists|?_where=exists(value,)

**Example**

Call the Find products service with the additional syntax to get a list of all the products in your system that matches your new scope:

`https://api.ibm.com/scinsights/run/api/products?_where=ge(expectedLeadTime,60)&le(agingThreshold,180)`

# Headers

1. API headers are like an additional source of information for every API call you make. 
1. Their job is to represent the meta-data associated with an API request and response.

API headlines tell you about:

* Request and Response Body
* Request approval
* Response caching
* Response cookies

**Where can I find the headers in my API request?**

* The headers will appear in the message body. 
* This is part of the data included in the request or response. 
* Headers usually come after the request line or response line.
* Headers are a key-value pair in clear-text string format separated by colon.

check out the example below:

`⁇`

  `"Key 1": "value 1",`

  `"key2": "value2",`

  `"key3": "value3",`

`⁇`

**Examples of API Headers**

Here are some of the most common API headers you encounter when testing any API.

1. Authentication: Contains authentication credentials for HTTP authentication.
1. WWW-Authenticate: The server may send this as an initial response if any kind of authentication is required before responding to the original source requested. Often this title follows response code 401, which means "illegal".
1. Accept-Charset: This header is equipped with the request and tells the server the acceptable character sets (for example UTF-8, ISO-8859-1, Windows-1251, etc.).
1. Content-type: Tells the client the type of media (eg application / json, application / javascript, etc.) to which a response was sent. This is an important header field to assist the client on how to properly process the response body.
1. Cache-control: The server-defined cache policy for this response allows the client to store and reuse a cached response as long as the cache-control title defines it.
If the API key is listed as a header, you need to set it in the title option of your HTTP request.
Like this:
`headers: {'Authorization': '[your API key]'}`

**What headers does this API have?**
* The most common for you are the headers used to authenticate. 
* These are often called the API key and secret, and the server will provide them in advance.
Some APIs do not require authentication, but you can use them immediately. But if you get a 401 error after making a request, it may require you to authenticate.

[Back to top](#Headers)

# Authentication and Authorization

Authentication|Authorization
---|---
* Authentication verifies who the user is.|* Authorization determines what resources a user can access.
* It works through passwords, one-time pins, biometric information, and other information provided or entered by the users.|* It works through settings that are implemented and maintained by the organizations.
* It is the first step of a good identity and access management process.|* It always takes place after authentication.
* It is visible to and partially changeable by the user.|* It is not visible or changeable by the user.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/authentication%20and%20authorization.png)

**What is Authorization and How does Authorization works in REST Web Services**

1. Authorization is the  process involves sending credentials from a remote access client to a remote access server in plain text or encrypted form using an authentication protocol. Authentication is the confirmation that the connection attempt is permissible. Recognition occurs after successful authentication.
1. It is the process of giving access to another. If you have the authority then you have access to that resource. Now you need to present the credentials to be accepted, and as we discussed earlier that process is called authentication. Authorization and authentication are therefore closely related terms and are often used interchangeably.
1. The server can authenticate and then authorize you to access private resource content. The image below shows the content after successful authentication.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/Authorization.jpg)

**Authentication**

Authentication is the process of proving that you are the person you want to be.

For e.g. while logging into your email account, you prove that you are you by providing a Username and a Password. If you have the Username and the Password you are who you profess to be. This is what Authentication means.

**Basic Authentication Flow**

* A REST request may have a special title, Authorization Header, which may contain any form of credentials (username and password). Upon receipt of a request with an authorization header, the server can validate credentials and allow you to access private resources.
In the code below we will type the URL and try to see what response we get:

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/Authentication%20code.png)

In the code above we are making an HTTP GET request to the last point. We have not added any authorized title to this code. So the expected behavior is that we will get the authorization error. If you perform this test, you will get the following output.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/Authentication%20code2.png)

The output clearly states that we have been given an "invalid or expired authentication key" error. This means that either the authentication information is missing or the information provided is invalid. Finally, the server rejects our request and gives an error response.

[Back to top](#Authentication-and-Authorization)

# Responses

When you send a REST request, the device will respond with a structured response in JSON format. The exact structure of the response depends on the source and URI of the request, but all responses are the same. The response includes all available sources from any point in the API.

In terms of API response, it can be simple XML or JSON or any other media type. Additionally, sometimes different applications use a REST API. Of these, one application may require response in XML format and the other in JSON format. We can develop such a REST API by programming them to send responses according to the input header of the HTTP request.

The Student class (Data Model/Object) will look something like this (using Java):

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/response1.png)

The XML response will be something like this:

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/response2.png)

The JSON response will be something like this:

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/response3.png)

The above response is not a complete response, only a response body. An HTTP response contains the status line, headers, and message / response body.

[Back to top](#REST-Tutorial-for-Beginners!)


