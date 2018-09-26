### Changes since v6.1:
- all color strings are of type `Highcharts.ColorString`
- all style options are of type `Highcharts.CSSObject`
- all style options do not contain a subtree anymore
- all style options have a JSON-based default value containing the subtree
- some function options are of type `Highcharts./*...*/CallbackFunction`
- if no default value is defined, the default value should be `undefined`
- in addition to `Array<T>`, a `Highcharts.Dictionary<T>` is defined
- if an option has child properties and itself is a generic type containing `*`, the child properties are an option object, that replaces `*`. For example: `items: Array<number|*>` would become `items: Array<number|ItemsOptions>`, where ItemsOptions contains the child properties.
