Before the Action will process new request it should be directed to this Action. This work is done by the **Router**.

#### Routes map basics

A **Router map** is a specially formatted file that tells to the Router what kind of requests is need to be routed to specified action.

```
GET  $/    com.example.ExampleController.index()
```

With this map router will route every `GET` request that satisfies for the `/` URI pattern to the `index()` action of `com.example.ExampleController` class.

In order to avoid writing the full path to the action there is a `use` macros.

```
use  com.example

GET  $/  ExampleController.index()
```

C-style comments are supported.

```
/*
 * It's a block comment.
 */

GET  $/  ExampleController.index()  \\ It's a line comment
```

Actually, request method and URI pattern are optional and can be written in any order.

```
ExampleController.index()

GET ExampleController.index()

GET $/ ExampleController.index()

$/ GET ExampleController.index()
```

With `$` you can specify a Regular expression with any number of capture groups. That capture groups can be given to the Action by specifying it's number in the Action arguments.

```
GET  $/user/(\w+)/project/(\w+)  ExampleController.project(1, 2)
```

By default, capture group type is String. But you can specify any other primitive type and it's will be auto converted if it's possible.

```
GET  $/page/(\d+)  ExampleController.index(1:int)

GET  $/user/(\w+)  ExampleController.user(1:String)
```

Also you can write constants in Action arguments directly. Just write that constant in double quotes.

```
GET  $/  ExampleController.index("whatever", "1.32329":float)
```

You can use number of useful predefined Actions.

```
// Simple render template with 200 OK
GET $/  view("example.html")

// Print string with 200 OK
GET $/  ok("Hello world")

// Push asset file from assets folder
GET $/assets/(.*) asset(1);

// Generate 404 Not Found
GET $/ notFound()
```

#### Advanced routing

The router works pretty simple. It looks from up to down over routes map to find a matched route and calles the specified Action. If Action return a `proceed()` or `null` value, it continues to go down and looks for next matching route. If no one founded, **404 not found** will be displayed. With this behavior it is possible to write more advanced router maps.

Router support `{ }` block operator. It's just groups number of actions in one route.

```
GET $/projects {

  ExampleController.someChecks()

  ExampleController.projects()

}
```

In that groups another routes with block operators can be written.

```
$/projects {
  ExampleController.someChecks()   // Return proceed()

  GET  ExampleController.projects()

  POST {
    ExampleController.prepareToSave()

    ExampleController.saveProject()
  }

}
```
