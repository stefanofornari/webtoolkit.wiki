# WEB API SUPPORT
The BeanShellApiHandler provides support for RESTful APIs. The main principle is to keep it simple and fluent.

## HTTP METHODS
With the principle of keep it simple, all APIs shall be invoked with POST HTTP actions only. Reasons:

* splitting the API in GET/POST/PUT/DELETE exposes HTTP details that a web developer may not be fully aware of (if not for the sake of using a RESTful API...)
* the methods are limited with a specific semanthic that does not necessarily match teh application semanthic
* looking at the API only it is never clear which HTTP method shall be used
* for security reasons, GET should be avoided as much as possible

## API
The structure of the API is as follows:

`/api/<command>/<handler>/<resource>`

for example:
