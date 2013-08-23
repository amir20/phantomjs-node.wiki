Welcome to the phantomjs-node wiki!

## Page settings

This property stores various settings of the web page. Initially we creating an empty page by **ph.createPageand** specify its properties **(page.set)** and after that open a page in it **page.open**.


```coffeescript
phantom = require("phantom")
userAgent = "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/28.0.1500.71 Safari/537.36"

phantom.create (ph) ->
  ph.createPage (page) ->
    page.set "settings.userAgent", userAgent
    page.open "http://www.google.com", (status) ->
      page.evaluate (->
        document.title
      ), (result) ->
        console.log "Page title is " + result
        ph.exit()
```

You can use all available settings properties from [WebPage API](https://github.com/ariya/phantomjs/wiki/API-Reference-WebPage#settings-object) specified through the point like `"settings.loadImages", true` or `"settings.javascriptEnabled", false`