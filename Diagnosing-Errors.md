## Using [PyCharm IDE](https://www.jetbrains.com/pycharm/)

Please see [this guide](https://www.jetbrains.com/help/pycharm/analyzing-external-stacktraces.html) on how to analyze stacks for Python.

## Common Errors

### Improper token

If the last line of your stack contains `improper token passed`, try these steps:
1. Make *sure* the first line of your `tokens.txt` has your generated Discord bot token, and it is correct.
1. Check if your bot is already running in any other terminals. It can only run one instance at a time.

### `ImportError`

See [PythonAnywhere's guide on fixing these](https://help.pythonanywhere.com/pages/DebuggingImportError).