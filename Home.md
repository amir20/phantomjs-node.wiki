This node module acts as a bridge between [PhantomJS](http://phantomjs.org/) and [Node.js](http://nodejs.org/).

## Setup
### Requirements
PhantomJS must be installed and available in the <a href="http://en.wikipedia.org/wiki/PATH_(variable)">PATH</a> environment variable. In other words, typing `phantomjs` in a Terminal should start PhantomJS. 

**OSX users**
XCode Command Line Tools must be installed. If you haven't already, simply install XCode through the App Store, then install the [command line tools](http://stackoverflow.com/questions/6767481/where-can-i-find-make-program-for-mac-os-x-lion).

### Compatibility
Phantomjs-node supports PhantomJS 1.3 and newer. At the moment of writing, it works perfectly with PhantomJS 1.9.1 (latest).

### Installation
Phantomjs-node is called `phantom` in the NPM repository. In order to install the module use:
`npm install phantom`

**Note**
The module will be compiled, hence compiling tools are needed. Furthermore, if the Operating System changes (e.g. Windows and OSX), the module has to be recompiled (reinstalled).

## Usage
You can use _almost_ all the methods listed on the [PhantomJS API page](https://github.com/ariya/phantomjs/wiki/API-Reference). Due to the async nature of the bridge, some things have changed, though:

* Return values (i.e. of `page.evaluate`) are returned in a callback instead
* `page.render()` takes a callback so you can tell when it's done writing the file
* Properties can't be get/set directly, instead use `page.get('version', callback)` or `page.set('viewportSize', {width:640,height:480}, callback)`, etc. Nested objects can be accessed by including dots in keys, such as `page.set('settings.loadImages', false)`
* Callbacks can't be set directly, instead use `page.set('callbackName', callback)`, e.g. `page.set('onLoadFinished', function(success) {})`

### Starting PhantomJS process
To spawn a new PhantomJS process, use `phantom.create(switches, options, callback)`. 
* Switches are [command line options](https://github.com/ariya/phantomjs/wiki/API-Reference#command-line-options), simply add them as comma separated Strings.  
* Options is an `Object` that may contain `port` (the bridge port) and `binary` (the PhantomJS binary name)
* Callback is a `function` that provides the PhantomJS object (`ph`)

Example:
```javascript
var phantom = require('phantom'), _ph
phantom.create("--web-security=no", "--ignore-ssl-errors=yes", { port: 12345 }, function (ph) {
    console.log("Phantom Bridge Initiated")
    _ph = ph
})
```
**Note** when calling `phantom.create()` multiple times, remember to change the used port!

### Creating WebPages
To create a new WebPage (see it as a browser tab), use `ph.createPage(callback)`.
* Callback is a `function` that provides the created [WebPage](https://github.com/ariya/phantomjs/wiki/API-Reference-WebPage) object

Example:
```javascript
var _page
_ph.createPage(function(page) {
    console.log("Page created!")
    _page = page
})
```

### Opening and closing pages 
Once the WebPage has been created, use `page.open(url, callback)` to open websites.
* Callback is a `function` that provides a `status` **string** (either `success` or `fail`), check this string to see if the page is open

For closing pages, use `page.close()`. Note that closing a page is the same as closing a browser tab, i.e. the "closed" `page` object cannot be used anymore. If you want to open a different URL using the existing page, simply call `page.open()` again.

Example:
```javascript
_page.open("http://www.google.com", function (status) {
    if (status == "success") {
        console.log("Page is open!")
        _page.close()
        //The following would yield an error:
        //_page.open("http://www.google.com", function(status) {
        //})
    }
})
```

### Evaluating pages
In order to interact with the PhantomJS page contents, use `page.evaluate(callback, [callback], [param])`.
The execution is sandboxed, the web page has no access to the phantom object and it can't probe its own setting (see [docs](https://github.com/ariya/phantomjs/wiki/API-Reference-WebPage#evaluatefunction-arg1-arg2--object)). The first `callback` is used to interact with the page, but since the execution is sandboxed if you need to pass arguments to it, you must add them as arguments of the `evaluate` call (only JSON-serializable arguments can be passed to the function).

Examples:
```javascript
_page.evaluate(function() {
    var title = document.querySelector("title").innerText
    console.log("The page title is "+title)
    //NOTE: this will be logged by the virtual page, 
    //i.e. in order to see it you need to set onConsoleMessage
})

_page.evaluate(function(selector) {
    var text = document.querySelector(selector).innerText
    console.log(selector + " contains the following text: "+text)
}, function(result) {}, "title")

_page.evaluate(
    function(selector) {
        var text = document.querySelector(selector).innerText
        return text
    }
  , function(result) {
        //this is not executed in the virtual page context (not sandboxed!)
        //this log will be printed in the Node console
        console.log("The element contains the following text: "+result)
    }
  , "title"
)
```

### Page settings (callbacks, properties)
As previously mentioned, because of the async nature of this bridge everything has to be done via callbacks. Here are some examples of [properties and callbacks](https://github.com/ariya/phantomjs/wiki/API-Reference-WebPage#properties-list):

**NOTE:** there are known issues with `page.set('onConsoleMessage'...)` so it is probably better to use `page.onConsoleMessage(function(msg) { ... })`. This new API was added around version 0.6.5. See: https://github.com/sgentle/phantomjs-node/pull/175

```javascript
_page.set('viewportSize', { width: 1920, height: 1080 }, function (result) {
    console.log("Viewport set to: " + result.width + "x" + result.height)
})

//possibly unsafe to use, can cause assertion crashes. see issues #130, #125, #137, and Pull Request #175
_page.set('onConsoleMessage', function (msg) {
    console.log("Phantom Console: " + msg)
})

_page.set('onUrlChanged', function(url) {
    console.log("New URL: "+url)
})

_page.set('onResourceRequested', function () {
    console.log("Resource requested..")
})

_page.set('onResourceReceived', function (res) {
    if (res.stage == 'end') {
        console.log("Resource received!")
    }
})

_page.set('onLoadStarted', function () {
    console.log("Loading started")
})

_page.set('onLoadFinished', function (status) {
    console.log("Loading finished, the page is "+(status == "success") ? "open." : "not open!"))
})
```

**Note** `onLoadFinished` fires each time a page is ready. This means that it will fire when you call `_page.open()` and then it will fire each time the page reloads. It will also fire once for each `iframe` inside the open page.
 
**Note** `onLoadFinished` firing does **not** mean all the page resources have been loaded. If you want to do something when everything is loaded, use `onResourceRequested` and `onResourceReceived` to keep track of the resources. For instance, you could increment a counter in `requested` and decrement it in `received`. 

### Supported properties
_[todo]_

### Supported callbacks
_[todo]_

### Supported functions
_[todo]_