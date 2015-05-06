#### First release

* More complex router, controllers do-lists. For example (routes.map):
```
// Using extension for list of controllers
GET /([a-zA-z]+) do {
    // Controller can return response for client or continue do extension
    com.example.ExampleController.check()    
    com.example.ExampleController.index(1:String)
}

// Using extension for one controller
POST /([a-zA-z]+)/post     com.example.ExampleController.post(1:String)
```
* Change controller methods return type. Use class `Result` that may contain `Response` instead of using `Response` for return type. It is for implementing previous item. That allow to continue do extension.
* Add controller methods:
    * `continue()`
    * `error(String message)`
    * `error(Exception e)` - sends `Internal Server Error`
    * ???
* More API in template processor
    - Add ???
* Load mime types from file.
* For default send http headers to disable browser cache.


