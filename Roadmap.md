#### First release

* ~~More complex router, controllers do-lists. For example (routes.map)~~ Done!
* ~~Send http headers to disable browser cache by default.~~ Done!
* ~~Add `proceed()` controller method~~ Done!
* ~~Add more useful controller methods such as `badRequest`, `internalServerError` and so on~~
* Add more informative error page
* Add more useful functions in template processor such as ~~`escape`~~, `format`, ~~`nlToBr`~~, ~~`urlEncode`~~, etc
* Load mime types from file
* Big file upload ('multipart/form-data' and row). Partly done
* Migrate from Mozilla Rhino to Oracle Nashorn JavaScript Engine
* Refactor cookies implementation. Make own `Cookie` class instead of using Netty's one, and add more simplified api to the `Request` class
* Change api for Response construct. 
* Implement build system for easy application deploy.
* ~~Add ability to pass data to Context.~~
* Add ability to call "micro" controllers from templates (?).
* ~~Change controll symbols in tepmlate processor ({% %} -> <% %>, {# #} -> <# #>)~~
* Refactor FugaApp and Context API.
* Implement resource manager. (one resource - multiple files)
* ~~Makes Controllers non-static.~~