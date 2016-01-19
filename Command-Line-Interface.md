The **command line interface (CLI)** helps you to manage your Elm-UI projects.

You can install the **cli** with the following command: `npm install elm-ui -g`, this will give you the `elm-ui` executable:

```
Usage: elm-ui [options] [command]

  Commands:

    install    Installs Elm dependencies
    new <dir>  Scaffolds a new Elm-UI project
    server     Starts development server
    build      Builds final files

  Options:

    -h, --help       output usage information
    -V, --version    output the version number
    -e, --env [env]  Environment
```

### New <dir>
The `new` command will scaffold the skeleton for a new Elm-UI application. For example `elm-ui new counter` will
create the following directory structure:

```
counter
├── config
|   └── development.json -- Environment configuration
├── source
│   └── Main.elm
├── stylesheets
│   └── main.scss
└── elm-ui.json
``` 

### Install
The `install` command will create / update the `elm-package.json` based on your `elm-ui.json` and install the Elm package dependencies.

### Server
The `elm-ui server` command will start a development server for your project on `http://localhost:8001`.

### Build
the `elm-ui build` command will build your final files into the `dist` directory:

```
counter
├── dist
│   ├── public
│   ├── index.html
│   ├── main.css
│   └── main.js
...
``` 