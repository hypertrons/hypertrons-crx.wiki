## Error: `husky - Command not found` when committing
* [issue #485](https://github.com/hypertrons/hypertrons-crx/issues/458)
* [Husky - trouble shoot](https://typicode.github.io/husky/#/?id=troubleshoot)

If you're running Git from an app and the command can be found in your terminal, this means that the PATH in your app is different from your terminal.

```
# unsets the hooks path if its different
$ git config --unset core.hooksPath

# To revert the git-flow hooks directory back to its default you need to reset the config to point to the default Git hooks directory.
$ git config gitflow.path.hooks .git/hooks
```