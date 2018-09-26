### Changes since v6.1:
- All color strings are of type `Highcharts.ColorString`.
- All style options are of type `Highcharts.CSSObject`.
- All style options do not contain a subtree anymore.
- All style options have a JSON-based default value containing the subtree.
- Some function options are of type `Highcharts./*...*/CallbackFunction`.
- If no default value is defined, the default value should be `undefined`.
- In addition to `Array<T>`, a `Highcharts.Dictionary<T>` is sometimes used.
- If an option has child properties and itself is a generic type containing `*`, the child properties are an option object, that replaces `*`. For example: `items: Array<number|*>` would become `items: Array<number|ItemsOptions>`, where ItemsOptions contains the child properties.
