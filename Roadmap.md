#### First release

* [Router] Allow to refer to uplevel capture groups
* [Router] Allow to add custom controllers for error pages (notFound, badRequest, etc)
* [HTTP] Load mime types from file
* [HTTP] Downloading HTTP request body as is into memory or file.
* [HTTP] Implement Cookies
* [General] Implement build system for easy application deploy.
* [API] Allow to setup custom template engine

#### Already done

* [Services] Change services main concept. Services shouldn't be a sheduled task anyway 
* [API] Change api for Response construct. 
* [Router] More complex router, controllers do-lists. For example (routes.map)
* [HTTP] Send http headers to disable browser cache by default.
* [API] Add `proceed()` controller method
* [API] Add more useful controller methods such as `badRequest`, `internalServerError` and so on
* [Templates] Add more useful functions in template processor such as `escape`, `format`, `nlToBr`, `urlEncode`
* [Templates] Migrate from Mozilla Rhino to Oracle Nashorn JavaScript Engine
* [API] Add ability to pass data to Context.
* [Templates] Change controll symbols in tepmlate processor ({% %} -> <% %>, {# #} -> <# #>)
* [API] Refactor FugaApp and Context API.
* [General] Implement resource manager. (one resource - multiple files)
* [API] Makes Controllers non-static.
