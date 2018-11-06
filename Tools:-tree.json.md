# Tools: tree.json
This file describes the options tree for Highcharts. It is available under [https://api.highcharts.com/highcharts/tree.json](https://api.highcharts.com/highcharts/tree.json).

## Content
- [Structure](#user-content-structure)
- [Changes since v6.1](#user-content-changes-since-v61)

## Structure
```TypeScript
interface INode {
    children: Dictionary<INode>;
    doclet: IDoclet;
    meta: IMeta;
}

interface IDoclet {
    access?: string;
    context?: string;
    default?: IDefault;
    defaultByProduct?: Dictionary<string>;
    defaultvalue?: string;
    deprecated?: boolean;
    description?: string;
    exclude?: Array<string>;
    extends?: string;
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

interface IMeta {
    filename: string;
    line: number;
    lineEnd: number;
    column?: number;
    default?: (boolean|number|string);
    fullname?: string;
    name?: string;
}

interface IDefault {
    value: string;
    product: Array<string>;
}

interface ISample {
    value: string;
    products: Array<string>
    name?: string;
}

interface ITags {
    originalTitle: string;
    text: string;
    title: string;
    value: string;
}

interface IType {
    names: Array<string>;
}
```

## Changes since v6.1
- All color strings are of type `Highcharts.ColorString`.
- All style options are of type `Highcharts.CSSObject`.
- All style options do not contain a subtree anymore.
- All style options have a JSON-based default value containing the subtree.
- Some function options are of type `Highcharts./*...*/CallbackFunction`.
- If no default value is defined, the default value should be `undefined`.
- Default type for options with child nodes is `*` instead of `Object`.
- In addition to `Array<T>`, a `Highcharts.Dictionary<T>` is sometimes used.
- If an option has child nodes and itself is a generic type containing `*`, the child properties are an option object, that replaces `*`. For example: `items: Array<number|*>` would become `items: Array<number|ItemsOptions>`, where ItemsOptions contains the child nodes.
