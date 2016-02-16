#### First release

* [Router] Allow to refer to uplevel capture groups
* [General] Add more informative error page
* [General] Load mime types from file
* [HTTP] Big file upload ('multipart/form-data' and raw). Partly done
* [HTTP] Refactor cookies implementation. Make own `Cookie` class instead of using Netty's one, and add more simplified api to the `Request` class
* [API] Change api for Response construct. 
* [???] Implement build system for easy application deploy.
* [???] Add ability to call "micro" controllers from templates (?).
* [API] Allow to add custom controllers for error pages (notFound, badRequest, etc)


##### Already done

* More complex router, controllers do-lists. For example (routes.map)
* Send http headers to disable browser cache by default.
* Add `proceed()` controller method
* Add more useful controller methods such as `badRequest`, `internalServerError` and so on
* Add more useful functions in template processor such as `escape`, `format`, `nlToBr`, `urlEncode`
* Migrate from Mozilla Rhino to Oracle Nashorn JavaScript Engine
* Add ability to pass data to Context.
* Change controll symbols in tepmlate processor ({% %} -> <% %>, {# #} -> <# #>)
* Refactor FugaApp and Context API.
* Implement resource manager. (one resource - multiple files)
* Makes Controllers non-static.