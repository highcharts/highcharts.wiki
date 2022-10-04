Symbols represent:
- 🟪: API Class Reference / TypeScript declarations
- 🟡: API Options / TypeScript declarations

JSDoc Tags
----------

| Tag           | 🟪 | 🟡 | Description |
|---------------|----|-----|-------------|
| `@class`      | 🟪 |     | |
| `@default`    |    | 🟡 | Expects a default value. Optionally can come first product keys curly brackets `{…}` separated by the pipe character `|`, to limit the default value to specific products. |
| `@deprecated` | 🟪 | 🟡 | Needs a version value to be included in TypeScript declarations. |
| `@function`   | 🟪 |     | |
| `@ignore`     | 🟪 |     | |
| `@name`       | 🟪 |     | |
| `@param`      | 🟪 |     | |
| `@private`    | 🟪 | 🟡 | When combining API Declarations and API Options, use after `@apioption`/`@optionparent` to avoid options exposure in [class reference](https://api.highcharts.com/class-reference/global). |
| `@readonly`   | 🟪 |     | |
| `@requires`   | 🟪 | 🟡 | |
| `@return`     | 🟪 |     | |
| `@see`        | 🟪 | 🟡 | |
| `@since`      | 🟪 | 🟡 | |
| `@throws`     | 🟪 |     | |
| `@todo`       | 🟪 | 🟡 | |
| `@type`       | 🟪 | 🟡 | Expects the type or the type union in curly brackets `{…}`. |
| `@version`    | 🟪 | 🟡 | |

Custom Tags
-----------

| Tag              | 🟪 | 🟡 | Description |
|------------------|----|-----|-------------|
| `@apioption`     |    | 🟡 | |
| `@declare`       |    | 🟡 | TypeScript only. Moves the type in declarations to an alias or interface with the given name. |
| `@extends`       |    | 🟡 | |
| `@ignore-option` |    | 🟡 | This will prevent an option from be picked up in API options. |
| `@parentoption`  |    | 🟡 | The properties of the following object get assigned to the given name path. |
| `@product`       | 🟪 | 🟡 | Product keys (as in `api.highcharts.com/…/` separated by spaces. As default options get assigned to all products. |
| `@productdesc`   |    | 🟡 | Adds a product-specific description. First comes the product keys in curly brackets `{…}` separated by the pipe character `|`, followed by the description to add. |
| `@sample`        |    | 🟡 | |
