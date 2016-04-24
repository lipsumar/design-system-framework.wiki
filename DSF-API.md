## General

### `dsf.init([configFile,]callback)`
Initialize DFS with user config. 

### `dsf.start()`  
Returns: _void_  
Starts DSF (shocking, I know). DSF will load local components (from `config.components-path`), external components (from `config.external-components`) and start watching files.

### `dsf.getConfig()`  
Returns: _Object_  
Returns the config as defined for the whole project (from `config.json`). To get Component specific config, see `Component.config`

## Base

### `dsf.getBaseCss(callback)`  
Returns: _String_  
Returns all CSS from components defined as "base" in `config.base.css`

## Components

### `dsf.getComponents()`  
Returns: _Array of Component_  
Returns all components.

### `dsf.getComponent(componentId[,callback])`  
Returns: _Component_ or _void_   
Returns a single component. Async if called with a callback. If called without a callback you must be sure the component is loaded.


## Events
_Or event-like at the moment. The way DSF handle events must be redefined._

### `dsf.whenLoaded(componentIds, callback)`  
`callback` will be executed once all `componentIds` (Array of String) are loaded (ie. found by DSF and resolved all dependencies). No parameter is passed to the callback.

### `dsf.onRebuild(callback)`  
Register a callback to be executed when a component rebuilds (ie. won't be executed for the first build)

```js
dsf.onRebuild(function(component){
  console.log(component.id + ' just finished rebuild');
});
```

## Factories

### `dsf.createPreviewDocument()`  
Returns: _PreviewDocument_  

### `dsf.getHandlebars()`  
Returns: _Handlebars_  
Returns the Handlebars instance used by DSF to render components.

### `dsf.getPreprocessor(name)`  
Returns: _module_  

