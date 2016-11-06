**ApiHandler** in the **ste.web.http.api** package provides support for RESTful APIs. The main principle is to keep it simple and fluent.

## HTTP METHODS
With the principle of keep it simple, all APIs shall be invoked with POST HTTP actions only. Reasons:

* splitting the API in GET/POST/PUT/DELETE exposes HTTP details that a web developer may not be fully aware of (if not for the sake of using a RESTful API...)
* the methods are limited with a specific semanthic that does not necessarily match teh application semanthic
* looking at the API only it is never clear which HTTP method shall be used
* for security reasons, GET should be avoided as much as possible

## API
The structure of the API is as follows:

`/api/<application>/<action>/<resource>`

## EXAMPLES

`/api/ab/get/contacts/my`
`/api/ab/get/contatcs/10`
`/api/ab/save/contatcs/my`
`/api/ab/save/contatcs/10`
`/api/ab/save/contatcs/10/address`
`/api/slideshow/pictures/111`
`/api/slideshow/store-if-empty/metadata/10/exif/creation-date`

## BeanShellApiHandler
BeanShellApiHandler splits the URL in the components `<application>`, `<action>`, and `<resource>`, which are used to look-up the beanshell scripts to be executed; these will be:

* `<webroot>/<application>/<resource[0]>/<application>.bsh`
* `<webroot>/<application>/<resource[0]>/<action>.bsh`

The application script (`<application>.bsh`) is optional and if available is executed before the action script (`<action>.bsh`).

Application, action and resource are passed to the bean shell script in the script variable `rrequest` (as RRequest object); this also contains the JSON object passed in the request (if any).

The return value shall be stored in a beanshell variable with the same name of the handler.

### EXAMPLE

**/api/store/[SAVE|LOAD]/items/&lt;n&gt;**
***

`<webroot>/store/items/save.bsh:`

    id = rrequest.resource[1];
    store(id, rrequest.body);
    
    items = new JSONObject("{ 'rc': '200' }");
    items.add("item", item);

`<webroot>/store/items/load.bsh:`

    id = rrequest.resource[1];`
    item = load(id);
    
    items = new JSONObject("{ 'rc': '200' }");
    items.add("item", item);