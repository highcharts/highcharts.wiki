# Tools: tree-namespace.json
This file describes the namespace for Highcharts. It is available under https://api.highcharts.com/highcharts/tree-namespace.json.

## Content
[Structure](#user-content-structure)

## Structure
```TypeScript
interface INode {
    doclet: IDoclet;
    children?: Array<INode>;
    meta?: IMeta;
}

interface IDoclet {
    description: string;
    kind: IKind;
    name: string;
    defaultValue?: (boolean | number | string);
    events?: Dictionary<IEvent>;
    fires?: Array<string>;
    isDeprecated?: boolean;
    isGlobal?: boolean;
    isOptional?: boolean;
    isPrivate?: boolean;
    isStatic?: boolean;
    parameters?: Dictionary<IParameter>;
    products?: Array<string>
    return?: IReturn;
    see?: Array<string>;
    types?: ITypes;
    values?: string;
}

interface IMeta {
    files: Array<IFile>;
}

interface IEvent {
    description: string;
    types: ITypes;
}

interface IFile {
    path: string;
    line: number;
}

type IKind = (
    'class' |
    'constructor' |
    'external' |
    'function' |
    'global' |
    'interface' |
    'member' |
    'namespace' | 
    'typedef'
);

interface IParameter {
    defaultValue?: (boolean|number|string);
    description?: string;
    isOptional?: boolean;
    isVariable?: boolean;
    types?: ITypes;
}

interface IReturn {
    description?: string;
    types?: ITypes;
}

type ITypes = Array<string>;

```
