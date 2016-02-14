### Creating new application

Every web application must contain at least main class, one controller and routes map.

Let's create simple cotroller that returns `Hello world!` for every client:

```
package com.example.controllers;

import com.bunjlabs.fugaframework.foundation.Context;
import com.bunjlabs.fugaframework.foundation.Controller;
import com.bunjlabs.fugaframework.foundation.Response;

public class HelloWorldController extends Controller {

    public Response index() {
        return ok("Hello world!");
    }

}
```

Now whe can add this controller to routes map. Just create file `default.routes` in `config/` directory with this content:

```
use com.example.controllers

GET $/ HelloWorldController.index()
```


and create main class:

```
package com.example;

import com.bunjlabs.fugaframework.FugaApp;

public class HelloWorldApp extends FugaApp {

	@Override
	public void prepare() {
		getRouter().load("config/default.routes");
	}

	public static void main(String[] args) throws Exception {
		new HelloWorldApp().start();
	}

}
```

Compile and run. After that open link `http://localhost:8080/` in your browser and there you can see Hello world!.
