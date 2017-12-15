Kaboodle is a watcher utility for use when NPM scripts do everything you'd need them to do. It's settings are stored in package.json, and it only runs NPM scripts.

You can download kaboodle from the [NPM registry](https://www.npmjs.com/package/kaboodle):

* `npm i -g kaboodle` - global
* `npm i -D kaboodle` - per project
* `yarn add kaboodle` - per project

Kaboodle reads its settings from the package.json in the current directory.

```javascript
{
  // ...
  "kaboodle": {
    "watch": {
      "css": [ "app/css/**/*", "app/scss/**/*.scss", "vendor/**/*.css" ],
      "server": "package.json"
    }
  }
}
```

In the above example, the `npm run css` task will be invoked whenever a file in any of the matching globs is changed. The server task will also be invoked if a package.json either exists or gets changed.

Kaboodle is a bit smart about running a task only once, so if you have a long running task that generates a lot of file changes (even files in the matching glob patterns) the task will only be invoked once. Once the process invoked by kaboodle exits, the next change detected by the watcher will trigger the task again. If the task exits with a non-successful exit code, the watches associated with that task will shutdown. Kaboodle will exit if all watchers are shutdown in this way.

You can terminate a running instance of Kaboodle entering ctrl-c at your terminal. When kaboodle is terminated it will send a kill signal to any processes it has started. No promises about any processes started by the child processes.