**ApiHandler** in the **ste.web.http.api** package provides support for RESTful APIs. The main principle is to keep it simple and fluent.

## HTTP METHODS
With the principle of keep it simple, all APIs shall be invoked with POST HTTP actions only. Reasons:

* splitting the API in GET/POST/PUT/DELETE exposes HTTP details that a web developer may not be fully aware of (if not for the sake of using a RESTful API...)
* the methods are limited with a specific semanthic that does not necessarily match teh application semanthic
* looking at the API only it is never clear which HTTP method shall be used
* for security reasons, GET should be avoided as much as possible

## API
The structure of the API is as follows:

`/api/<action>/<resource>`

## EXAMPLES

`/api/get/profiles/my`
`/api/get/profiles/10`
`/api/save/profiles/my`
`/api/save/profiles/10`
`/api/save/profiles/10/address`
`/api/delete/pictures/111`
`/api/store-if-empty/metadata/10/exif/creation-date`

## BeanShellApiHandler
BeanShellApiHandler splits the URL in the components <action>, and <resource>; the first element of <resource> is used to lookup the beanshell script, which will be:

`<webroot>/<resource[0]>.bsh`

<command> is passed to the bean shell script in the script variable `action` (as a String);
<resource> is passed to the bean shell script in the script variable `resource` (as RResource object); this also contains the JSON object passed in the request (if any).