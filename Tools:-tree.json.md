# Tools: tree.json
This file describes the options tree for Highcharts. It is available under [https://api.highcharts.com/highcharts/tree.json](https://api.highcharts.com/highcharts/tree.json). The `tree.json` file is created by JSDoc with the [highcharts-documentation-generators/jsdoc/plugins/highcharts.jsdoc.js](https://github.com/highcharts/highcharts-documentation-generators/blob/master/jsdoc/plugins/highcharts.jsdoc.js) plugin and is based on the doclets in the `./js` directory. 

## Content
- [How To Use It](#user-content-how-to-use-it)
- [Structure](#user-content-structure)
- [Changes](#user-content-changes)
  - [Changes since v7.0](#user-content-changes-since-v70)
  - [Changes since v6.1](#user-content-changes-since-v61)

## How To Use It

You can use this file to generate all additional interfaces of the `Highcharts.Options` interface. The root dictionary of the `tree.json` file is the `Highcharts.Options` interface itself. The following steps (preferably as a recursion) are necessary to produce a complete tree out of the file:

1. Look at each node for the `doclet.extends` property. If you find one, split the string by space and comma and go to the corresponding node. While going along every node path check each node for a `doclet.extends` property and fulfil these (ones) before going on. Otherwise you might not find your original corresponding node you are looking for.

2. First look there (at the corresponding node) for the `doclet.extends` property as well, and repeat there all these step list first, before you continue with the third step.

3. **Copy** all doclet properties from there (the corresponding node), that the current node is missing.

4. **Copy** all children nodes from there except for the ones, that are listed by the `doclet.exclude` array.

Now you have a complete tree, which you might like to filter, or use as the source for a wrapper. The following steps (preferably as a recursion) are necessary to generate all interfaces out of the tree: 

1. Create for each node with children a blank interface and name it accordingly to you platform. For TypeScript the following steps are like this:

   1. Join the full node path and capitalize each path element's first letter. For example `plotOptions.series` becomes `PlotOptionsSeries`.

   2. Remove every `Options` string in the name and attach it to the end. For example `PlotOptionsSeries` becomes `PlotSeriesOptions`.

2. Add all children to the interface with the following conditions:

   1. If a child of the node has children itself, repeat this step list for this child and apply the generated interface as the property type. For example the `series` property of `plotOptions` becomes of type `PlotSeriesOptions` in TypeScript.

   2. If a child of the node has children itself and the child's property type is not of kind `*` (any), but instead of a generic like `Array<*>`, only the `*` gets replaced with the interface type. For example the `data` property with type `Array<*>` of the `series.line` option becomes of type `Array<SeriesLineDataOptions>` in TypeScript.

Now you have the complete set of interfaces for all options.

## Structure
```TypeScript
export interface INode {
    children: Utils.Dictionary<INode>;
    doclet: IDoclet;
    meta: IMeta;
}

export interface IDoclet {
    access?: string;
    context?: string;
    declare?: string;
    default?: (boolean|null|number|string);
    defaultByProduct?: Utils.Dictionary<string>;
    defaultvalue?: string;
    deprecated?: (boolean|string);
    description?: string;
    exclude?: Array<string>;
    extends?: string;
    internal?: boolean;
    products?: Array<string>;
    sample?: ISample;
    samples?: Array<ISample>;
    see?: Array<string>;
    since?: string;
    tags?: Array<ITags>;
    type?: IType;
    undocumented?: boolean;
    values?: string;
}

export interface IMeta {
    column?: number;
    default?: (boolean|null|number|string);
    filename?: string;
    fullname?: string;
    line?: number;
    lineEnd?: number;
    name?: string;
}

export interface IDefault {
    value: (boolean|null|number|string);
    product: Array<string>;
}

export interface ISample {
    value: string;
    products: Array<string>
    name?: string;
}

export interface ITags {
    originalTitle: string;
    text: string;
    title: string;
    value: string;
}

export interface IType {
    names: Array<string>;
}
```

Changes
-------

### Changes since v7.1
- Add new type alias `Highcharts.ColorType`, that includes `Highcharts.ColorString`, `Highcharts.GradientColorObject`, or `Highcharts.PatternObject`.

### Changes since v7.0
- All color options are of type `Highcharts.ColorString`, `Highcharts.GradientColorObject`, or `Highcharts.PatternObject`
- All dataLabels options are of type `Highcharts.DataLabelsOptionsObject` or an inheritance.

### Changes since v6.1
- All color strings are of type `Highcharts.ColorString`.
- All style options are of type `Highcharts.CSSObject`.
- All style options do not contain a subtree anymore.
- All style options have a JSON-based default value containing the subtree.
- Some function options are of type `Highcharts./*...*/CallbackFunction`.
- If no default value is defined, the default value should be `undefined`.
- Default type for options with child nodes is `*` instead of `Object`.
- In addition to `Array<T>`, a `Highcharts.Dictionary<T>` is sometimes used.
- If an option has child nodes and itself is a generic type containing `*`, the child properties are an option object, that replaces `*`. For example: `items: Array<number|*>` would become `items: Array<number|ItemsOptions>`, where ItemsOptions contains the child nodes.