DSF currently supports 3 kinds of plugins:
* Gulp plugins
* UI plugins
* DSF plugins

## Gulp plugins

[Gulp](http://gulpjs.com/) plugins transform your source files. You can define Gulp plugins via the [config file](https://github.com/lipsumar/design-system-framework/wiki/config.json) in the entry `process`. Example:

```json
{
  "process": {
    "css": [
      "gulp-sass",
      "gulp-clean-css"
    ],
    "html": [
      "gulp-lipsum-vars"
    ]
  }
}
```
DSF handles each type of resources separately.

## UI Plugins

Currently known as "Inspector plugins". The inspector is the lower area of the UI. It is meant to be the home of useful plugins and always reflect the current component shown in the UI. It can be used for all sorts of things: documentation, todos, code analyser, accessibility analyser, visualizing dependencies...

Because these plugins live in the front-end, they can use much richer interfaces than CLI tools. And because they have a nodeJS counter-part, they can implement virtually anything: from persistent storage to deployment to even help Skynet destroy humanity _(wait, what are we doing here again?)_

For instance, I'm currently developing a plugin that allows to specify a URL (returning a JSON) and pipe the values directly through the components, live in the UI. The point is to test components with actual values as soon as possible. Imagine being able to plug actual posts from a website you're re-designing.

The API is not final yet but you can take a look at the directory `plugins/` where the native plugins are. `dsf-doc` is very simple. Look into **DSF plugins** for the nodeJS part.


## DSF Plugins

Sky is the limit. Plug into DSF and make it do cool things. Here is a simple example that exports the components into a static website (commonly called a styleguide): <https://github.com/lipsumar/dsf-export-static>

More documentation on plugins to come. Drop me a line on the [gitter channel](https://gitter.im/lipsumar/design-system-framework) if you need more.
