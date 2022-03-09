# REST Tutorial for Beginners!

# Table of Contents



# Introduction to REST API

1. Representational State Transfer (REST) is an architectural style that defines a set of restrictions that must be used to create web services. The REST API is a simple and flexible way to access web services without any processing.
1. REST technology is generally preferred over more robust Simple Object Access Protocol (SOAP) technology because REST uses less bandwidth and is simpler and more flexible for Internet use.
 1. It is used to retrieve or provide certain information from a web service. All communications via the REST API use HTTP request only.

![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/rest-api-model-1.png)

## History of REST API

1. In 2000, Roy Fielding and a group of developers decided to create a standard so that any server could talk to any other server. In his 2000 PhD he defined the REST and the architectural limitations described above. Dissertation at the University of California, Irvine. These universal rules make it easy for developers to integrate software.
1. Salesforce was the first company to sell an API in 2000 as part of its "Internet as a Service" package. However, only a few developers can use the complex XML API. EBay then created a REST API that expanded its market share to any site that could access its API. This caught the attention of another e-commerce giant, and in 2002 Amazon announced its API.
1. Flickr launched its own RESTful API in August 2004, enabling bloggers to easily embed images on their sites and social media feeds. Facebook and Twitter released their APIs in 2006, and the sites were scrapped under pressure from developers who created the "Frankenstein" APIs. When Amazon launched Web Services (AWS) Cloud in 2006, developers were able to access data space within minutes using AWS's REST API, and the demand for public APIs increased exponentially.

Since then, developers have adopted RESTful APIs, which they use to add functionality to their websites and applications. Today, REST APIs are considered the "backbone of the Internet".
![](https://github.com/ChinjuPrasanth/Assignment-03/blob/main/Archircture%20of%20rest.PNG)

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

1. RESTful Systems

1. REST stands for Representative State Transfer and API stands for Application Program Interface. 
1. REST is a software architectural style that defines a set of rules that must be used to create web services. 
1. Web services that follow the REST architectural style are called **RESTful web services**. 
1. It allows systems that request access and management of web resources using unified and predetermined rules. 
1. Interference on REST-based systems is done through the Internet's** Hypertext Transfer Protocol (HTTP)**.

A rest system includes:

1. Client requesting resources.
1. Server with resources.

It is important to create REST APIs that meet industry standards, which facilitates development and increases client adoption.

**Rules of the REST API: ** 

There are some rules to keep in mind when creating REST API endpoints.

•	REST is resource or name based rather than function or function based. This means that the URI of a REST API should always end in a name.

**Example:** / api / users is a good example, but / api? Type = users is a bad example of creating a REST API.