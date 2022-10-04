Symbols represent:
- 🟪: API Class Reference / TypeScript declarations
- 🟡: API Options / TypeScript declarations

JSDoc Tags
----------

| Tag           | 🟪 | 🟡 | Description |
|---------------|----|-----|-------------|
| `@class`      | 🟪 |     | |
| `@default`    |    | 🟡 | |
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
| `@productdesc`   |    | 🟡 | Adds a product-specific description. First the product key in curly brackets `{…}`, followed by the description to add. |
| `@sample`        |    | 🟡 | |
