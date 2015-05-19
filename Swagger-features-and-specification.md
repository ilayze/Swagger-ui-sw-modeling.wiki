## Quick Introduction

Swagger is made up of three components:
- Server: hosts the REST APIs description that you want to use.
- Client: uses the REST APIs description from the server.
- UI: Reads a description of the APIs from the server and renders it as a web-page and an interactive sandbox to play with the APIs.

### Server
The typical place to start with a Swagger implementation is with the server.
A server will have some number of APIs as well as a api-docs url (something like http://yourhost.com/api-docs).
The api-docs URL is the starting point for Swagger. It contains a JSON description of the resources that are available.

### Client
The client is any application that wants to use the APIs on the server.
The client is given a URL that points to the api-docs and converts the JSON into an object that can used to call the REST APIs.
Clients are available in any number of languages, making it very easy to quickly implement REST APIs that have been documented with Swagger without requiring much new code.

### UI
Finally, the Swagger UI serves a double-purpose as documentation and a way to enable developers to play around with the REST APIs without actually having to write any code.
The default Swagger UI can be seen at the [pet store demo](http://petstore.swagger.wordnik.com/).
The default Swagger UI includes a box at the top of the screen for typing in the URL for any api-docs.
Since the Swagger UI is completely dynamic, it will read in the api-docs from any site and render the API documentation and enable the calling of the REST APIs.
The default Swagger UI can be installed through `npm install swagger-ui`, and the HTML templates can be modified to your liking.
