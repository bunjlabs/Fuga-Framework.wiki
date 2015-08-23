#### First release

* ~~More complex router, controllers do-lists. For example (routes.map)~~ Done!:
```
// Extension parameters are optional
com.example.ExampleController.index()
GET com.example.ExampleController.index()
GET $/hello com.example.ExampleController.index()

// Using extension for list of controllers
GET $/ {
    // Controller can return response for client or continue to do current extension
    com.example.ExampleController.check()
    com.example.ExampleController.index()
}

// Using nested extensions
GET $/(.*) {
    // Always check auth
    com.example.ExampleAuthController.auth()

    GET $/ com.example.ExampleController.index()
    GET $/page/([a-zA-Z0-1]+) com.example.ExampleController.page(1:String)
    GET $/page/([a-zA-Z0-1]+)/edit {
       POST com.example.ExampleController.post()
       GET com.example.ExampleUploadController.edit()
   }
}

// Using extension for one controller
POST $/([a-zA-z]+)/post com.example.ExampleController.post(1:String)

// Using predefined default controllers
GET $/(.*) asset(1:String)
GET $/(.*) view("index.html")

// Import package
using com.example
GET $/ ExampleController.index()
GET $/ com.example.ExampleController.index()
```
* Change controller methods return type. Use class `Result` that may contain `Response` instead of using `Response` only for return type. That allow to continue do next extensions.
* Add controller methods:
    * ~~`continue()`~~ Done!
    * ~~`forward(String controller, Object ... params)`~~ Deprecated
    * `error(String message)`
    * `error(Exception e)`
    * ???
* Add more useful exception handler
* More API in template processor
    - Add ???
* Load mime types from file.
* ~~For default send http headers to disable browser cache.~~ Done!


