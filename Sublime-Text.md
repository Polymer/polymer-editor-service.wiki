Sublime Text is supported via the [LSP package](https://github.com/tomv564/LSP).

#### Prerequisites

1. Sublime Text 3.0 or greater
2. NodeJS v6 or greater

#### Install `polymer-editor-service`:

```
$ npm install -g polymer-editor-service
```

Note down the path to the `polymer-editor-service` binary

```
$ which polymer-editor-service
/Users/rictic/.nvm/versions/node/v8.4.0/bin/polymer-editor-service
```

#### Install the LSP Package

In sublime text, press Ctrl-Shift-P (Cmd-Shift-P on Mac) and select `Package Control: Install Package`.

Then, select the `LSP` package.

#### Configure LSP

In sublime text, press Ctrl-Shift-P (Cmd-Shift-P on Mac) and select `Preferences: LSP Settings`

Add a polymer-ide entry to the clients section like so. This is a complete example of what your LSP Settings might look like. You'll have to fill in the command with the path to the polymer-editor-service binary on your system:

```json
{
  "clients": {
    "polymer-ide": {
      "command": ["PASTE THE PATH TO polymer-editor-service HERE"],
      "scopes": ["text.html", "source.html", "source.js", "source.css"],
      "syntaxes": [],
      "languageId": "polymer-ide",
      "settings": {
        "polymer-ide": {
          "analyzeWholePackage": false,
          "fixOnSave": false
        }
      }
    }
  }
}
```

#### Restart Sublime Text

Open a polymer project directory in sublime. Add a typo an HTML Import, and you should get a diagnostic describing the error.