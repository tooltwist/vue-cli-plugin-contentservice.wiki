This plugin makes a few modifications to your project.
### package.json
Adds dependencies for `font-awesome`, `bulma`, and `vue-contentservice`.

### main.js or main.ts
1. Imports vue-contentservice.
2. Add `require` statements for `font-awesome`, `bulma`, and `vue-contentservice`.
3. Call Vue.use(ContentService, ...)
4. Replaces all instances of 'App' with 'App2'.

### Add an example app
The file `src/App2.js` is pretty much the same as the existing `src/App.js` (which we didn't want to touch) but instead involves our example page instead of the _HelloWorld_ component.

### Add an example page

The file `src/pages/ContentServiceExample.vue` displays managed content.


## Backing out changes

If you accidentally run this Vue CLI plugin on a project, and don't have a backup (oops), you can back out the changes by removing the examples files, removing the dependencies from package.json, and undoing the changes to `main.js`.
