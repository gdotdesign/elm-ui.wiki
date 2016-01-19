Elm-UI supports different configurations for different environments.

### Configuration Files

The `config` directory contains the **environment configurations** for your projects:
```
project
├── config
|   ├── production.json
|   ├── staging.json
|   └── development.json
``` 
Each of these contains data in **JSON** format like so:
```
{
  "key": "value",
  ...
}
```

### Reading configuration
To read configuration variables you need to use the `Ui.Utils.Env` module and a **json decoder**:
```elm
import Ui.Utils.Env as Env
import Json.Decoder as Json

configValue : String
configValue = 
  -- Get the value of "key" with the fallback value "default value" with a string decoder
  Env.get "key" "default value" Json.string
```
If the decoding fails or there is no key in the configuration a console message will be displayed.

### Specifying Environment
You can specify which environment to use with the `-e` or `--env` options when using the **cli**, the default environment is **development**.

**Examples:**
 * `elm-ui build -e production` - Build files using **production** configuration
 * `elm-ui server -e staging` - Run the development environment using **staging** configuration
