Tasks tracked [here](https://github.com/mixmaxhq/custody/projects/1).

# Options

## js-plugins

The only plugin "framework" I can find online is [js-plugins](https://www.npmjs.com/package/js-plugins). Pros: 

* nice [conceptual model](https://www.npmjs.com/package/js-plugins#concepts) (particularly the extension point bit)
* plugins are automatically registered with the host app (depending on how the host app ["scans"](https://www.npmjs.com/package/js-plugins#loading-plugins) for plugins)

Cons:

* doesn't appear to support configuration files, i.e. user can't whitelist plugins—all host plugins in a given [install directory](https://www.npmjs.com/package/js-plugins#loading-plugins) will be loaded
* plugin configuration is defined in `package.json`, which makes sense given the framework's model; but would be nice if everything could be defined in the main export

## Own framework

Given the limitations of js-plugins, I think we should **explore defining our own plugin framework**, configured like [ESLint](https://eslint.org/docs/user-guide/configuring#configuring-plugins) but possibly with a conceptual model similar to js-plugins' (need to **look into what ESLint's looks like**).

By default this would use a configuration file located located at `~/.custodyclirc` but we could support local configuration files or a `-c` flag in the future.

It would be nice if globally-installed plugins could offer to **register themselves into that file**, possibly using [`is-installed-globally`](https://github.com/sindresorhus/is-installed-globally).

## Plugin API

### Users

* `.custodyrc` like [Babel](https://babeljs.io/docs/en/next/plugins#plugin-shorthand)?

### Custody

* `custody.debug` === `debug(msg) { screen.debug(msg); }`.

### Plugins

* Return an object e.g. `{ commands }` (like [Babel](https://github.com/jamiebuilds/babel-handbook/blob/master/translations/en/plugin-handbook.md#toc-writing-your-first-babel-plugin)) or call an explicit API e.g. `custody.addCommand` (like…)?

#### Commands

```js
commands(process, state) {
  return [
    [shortcut, commandDescription]  // Ex: [opts.key || 't', new RestartServer(process)]
  ];
]
```

```js
class RestartServer {
  // TODO
  static async supports(process) {
	const cwd = await getWorkingDirectory(process);
    try {
      statSync(path.join(cwd, 'app.js'));
      return true;
    } catch (e) {
      if (e.code === 'ENOENT') {
        return false;
      }
      throw e;
    }   
  }

  constructor(process) {
    this.process = process;
  }

  get verb() {
    return 'restart (just the server)';
  }

  async toggle() {
    const cwd = await getWorkingDirectory(this.process);
    return exec('touch app.js', { cwd });
  }
}
```

#### Notes

* Don't cache `process` objects ([link](https://github.com/mixmaxhq/custody-plugin-command-watch/pull/1#discussion_r285272908))
* Try to conditionalize `commands` ([link](https://github.com/mixmaxhq/custody-plugin-command-watch/pull/1#discussion_r285277514))
* Which plugins are suitable for inclusion in the `@custody` scope ([link](https://github.com/mixmaxhq/custody-plugin-command-watch/pull/1#discussion_r285270770))
* When to call `setNeedsReload` ([link](https://github.com/mixmaxhq/custody-plugin-command-watch/pull/1#discussion_r285227681))
* Use `debug` vs. `console.log`, and how ([link](https://github.com/mixmaxhq/custody-plugin-command-watch/pull/1/files#r285322161))