# tree.json

Changes since v6.1:
- all color strings are of type `Highcharts.ColorString`
- all style options are of type `Highcharts.CSSObject`
- all style options do not contain a subtree anymore
- all style options have a JSON-based default value containing the subtree
- some event functions are of type 'Highcharts.[...]CallbackFunction'
- if no default value is defined, the default value should be `undefined`
