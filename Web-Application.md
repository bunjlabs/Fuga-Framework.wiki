Any Web Application that uses Fuga Framework must include:
* Main class
* Controllers
* Routes map

#### Main Class

Main class must extends `FugaApp` class and override method `prepare()`. In that method you can perform basic configuration. Example:

```
package com.example;

import com.bunjlabs.fugaframework.FugaApp;

public class HelloWorldApp extends FugaApp {

    @Override
    public void prepare() {
        getConfiguration().load("config/app.properties");

        getRouter().load("config/default.routes");
    }

    public static void main(String[] args) throws Exception {
        new HelloWorldApp().start();
    }
}
```

All application files including configuration ones, templates and assets are processed by embedded Resource Manager. By default it's trying to load all resources from current application directory. If it fails, resource manager will try get resources from classpath. If you want to load resource from classpath only (within jar file) you can use method `loadFromResources()`. If you have your own implementation of resource file, you always can load them by passing an `InputStream` into `load()` method.
