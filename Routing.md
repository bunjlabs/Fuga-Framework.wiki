Before the Action will process new request that request should be directed to this Action. This work is done by the **Router**.

#### Routes map basics

A **Router map** is a specially formatted file that tells to the Router what kind of requests need to be routed to specified action.

```
GET  $/    com.example.ExampleController.index()
```

There we route every `GET` request that satisfies to the `/` URI pattern to the `index()` action.

In order to avoid writing the full path to the action there has a `use` macros.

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

With `$` you can specify a Regular expression with any number of capture groups. That capture groups can be given to the Action by specifying it number in the Action arguments.

```
GET  $/user/(\w+)/project/(\w+)  ExampleController.project(1, 2)
```

By default capture group is given as a String. But you can specify any primitive type and it's will be auto converted.

```
GET  $/page/(\d+)  ExampleController.index(1:int)

GET  $/user/(\w+)  ExampleController.user(1:String)
```

Also you can directly write constants in Action arguments. Just write that constant in double quotes.

```
GET  $/  ExampleController.index("whatever", "1.32329":float)
```

#### Advanced routing

The router works pretty simple. It looks from up to down over routes map to find a matched route and call the specified Action. If Action return a `proceed()` or `null` value, it's continues to go down and find next matching route. If no one founded, just **404 not found** will be displayed. With this behavior is possible to write more advanced routes maps.

Router support `{ }` block operator. It's just groups number of actions in one route.

```
GET $/projects {

  ExampleController.someChecks()

  ExampleController.projects()

}
```

In that groups can be written another routes with block operators.

```
$/projects {
  ExampleController.someChecks()

  GET  ExampleController.projects()

  POST {
    ExampleController.prepareToSave()

    ExampleController.saveProject()
  }

}
```
