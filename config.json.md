You can configure DSF via a file called `config.json` at the root of your project.

Each component can override this configuration with its own local `config.json`.

## Example

```json
{
  "components-path": "Components/",
  "process": {
    "css": [
      "gulp-sass",
      "gulp-clean-css"
    ],
    "html": [
      "gulp-lipsum-vars"
    ]
  },
  "glob": {
    "css": "*.{css,sass}",
    "html": "*.html",
    "js": "*.js",
    "doc": "doc.md"
  },
  "external-components": {
    "normalize.css": {
      "component-path": "./node_modules/normalize.css/"
    }
  },
  "base": {
    "css": [
      "normalize.css",
      "Base"
    ]
  },
  "plugins": [
    "./node_modules/dsf-export-static"
  ]
}
```

### `components-path`

**Default**: `"Components/"`

The path to a directory containing **multiple** components.

```json
{
  "components-path": "src/components"
}
```

### `component-path` (singular)

**Default**: _none_

The path to a directory containing **a single** component.

```json
{
  "component-path": "node_modules/normalize.css/"
}
```

### `glob`

This is how you tell DSF how to find different resource types inside each component folder.

```json
{
  "glob": {
    "css": "*.{css,sass}",
    "html": "*.html",
    "js": "*.js",
    "doc": "doc.md"
  }
}
```

### `external-components`

**Default**: _none_

Additional components out of `components-main`, such as a CSS reset, framework or components from other repositories.

The key is the name of the component (whatever you like) and the value is the same configuration as this one.

```json
{
  "external-components": {
    "normalize.css": {
      "component-path": "node_modules/normalize.css/"
    }
  }
}
```



### `base`

Allows to define some components as a base for all the others. This is typically a CSS framework or reset.

**Default**: _none_

An object containing a `css` and `js` keys. The value is an array of component names.

The components must be defined via `components-path` or `external-components`

```json
{
	"base":{
		"css": [
			"normalize.css"
		]
	}
}
// note: only CSS is supported at the moment
```


### `process`

Process files using Gulp plugins. More configuration to come.

```json
{
  "process": {
    "css": [
      "gulp-less",
      "gulp-clean-css"
    ],
    "html": [
      "gulp-lipsum-vars"
    ]
  }
}
```

### `plugins`

Specify DSF plugins to use (npm modules).

```json
  "plugins": [
    "dsf-export-static"
  ]
```
Learn more about the [plugins](https://github.com/lipsumar/design-system-framework/wiki/Plugins).