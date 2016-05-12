## Next steps

See [milestones](https://github.com/lipsumar/design-system-framework/milestones)


## Planned features for v1.0

### Plugin support `0.4`
Gulp and "DSF plugins". A DSF plugin can add functionalities to DFS (to the API, server and UI)

### functional "watch" `0.5`
creating/editing new components should be picked up by dsf and the UI refreshed accordingly

### dynamic "lipsum vars" (via [`gulp-lipsum-vars`](https://github.com/lipsumar/gulp-lipsum-vars))
{{vars}} are populated with lipsum content.

### dynamic docs `0.4`
* docs are rendered in the UI: code & markdown doc (via plugin)
* export a standalone static styleguide (via plugin)

### transpile solution
even a basic one, make it possible to transpile to something usable by wordpress or a popular server-side non-js template engine (via plugin)

### modifiers `0.5.6 - partial`
handle component modifiers (in BEM terms).  
partial support in 0.5.6, needs a plugin to register the variations (DSF doesn't decide how to separate variations in files, you do)

### CLI tool
helper to launch server, kickstart a component, install a plugin (other idea?)