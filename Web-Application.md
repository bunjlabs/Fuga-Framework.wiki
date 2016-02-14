### Web Application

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

All application files include configurations, templates, assets are processed by embedded Resource Manager. By default it's try to load all resource from current application directory. If it does not exists, resource manager will try get resources from classpath. If you want to load resource only from classpath (within jar file), you can use method `loadFromResources()`. If you have own implementation of resource file you always can load resources by passing a `InputStream` into `load()` method.
