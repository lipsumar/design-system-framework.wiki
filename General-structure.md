* [Main modules](#main-modules)
  * [Server](#server)
  * [DSF](#dsf)
* [Models](#models)
  * [ComponentCandidate](#componentcandidate)
  * [Component](#component)
  * [PreviewDocument](#previewdocument)
* [Sub modules](#sub-modules)
  * [Pre\-processors](#pre-processors)
* [UI](#ui)


The main entry point is `cli.js`. 

The only thing it does at the moment is start the server (`lib/server.js`) and open <http://localhost:3000>. (Currently the server will require and start `dsf` itself, which might be better handled by `cli.js`)

## Main modules

### Server
The server should only be responsible for server stuff: serving static assets, routing, handle websockets. Generally speaking, it's the glue between the front end and DSF. The server shouldn't know much.

### DSF
The main module, the brain. DSF is a singleton and exposes an API (something like the `grunt` object). It is the module in charge of loading components (find, create them), reacting to filesystem changes (might move to another module) and providing other objects such as preprocessors, PreviewDocument or Handlebars.

## Models

### ComponentCandidate
When DSF finds a path that _might_ be a component, it creates a `ComponentCandidate` with that path. The candidate has a main method `resolve` to find out if it is actually a component or not.

### Component
Once a `ComponentCandidate` is successfully resolved, a `Component` is created. This model is in charge of building the component's code (HTML, CSS and JS) according to its configuration. To do so it resolves its own dependencies, cache resources and register Handlebars partials.

### PreviewDocument
The rendering of a single component is made in a `PreviewDocument`, a basic HTML page containing only the needed HTML, CSS and JS.

## Sub modules

I call them sub modules for a lack of a better name. They should be seen a "grunt contrib"-like modules. They currently live in the DSF codebase, but they could eventually get their own repos (tbd).

At the time of writing (0.2.0) there is only one: the [Less CSS](http://lesscss.org/) preprocessor

### Pre-processors  
`lib/preprocessors/`

This family of sub module is transforming the code the developer writes into code the browser can work with. It could be any language. A preprocessor is only expected to do one thing: accept a string and return a string.


## UI
The UI lives in `public/`, the directory used by the server to serve static files from. Anything inside `public/` is accessible via http://localhost:3000, such as the UI in `index.html`.