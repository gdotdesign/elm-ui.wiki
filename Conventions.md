Elm-UI embraces the **convention over configuration** design paradigm, that means that there are a few rules you need to follow.

### Directory Structure
You need to use this directory structure if you want to use the **[[cli|Command-Line-Interface]]**.

```
project
├── config
|   └── development.json -- Environment configuration
├── source
│   └── Main.elm -- The Main elm module
├── stylesheets
│   └── main.scss -- The main entry point for styles
└── elm-ui.json
``` 

### elm-ui.json
The `elm-ui.json` in your root folder is where you configure your **elm package**, this is essentially
the same as `elm-package.json`, it has the same fields and everything. 

It is needed because we need to link the Elm-UI source code to the source code of your project, so we generate the `elm-package.json` from this file and add the directory of the Elm-UI source to the **source-directories** field, but this location is different depending on how Elm-UI is intalled.

Also we need the **dependencies** field to be up to date with the Elm-UI, so if there are packages that are exists in both the Elm-UI ones take priority.

The `elm-package.json` is only generated when running the `elm-ui install` command. 