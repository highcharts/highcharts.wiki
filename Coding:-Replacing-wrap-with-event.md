Usage of **`wrap`** is not compatible with async ESM imports and therefore has become deprecated.
Instead the event system has been improved to make it suitable as an alternative to the **`wrap`** method.
The following steps have to be addressed to make the transition to events work:

1. The function of interest has to emit an event with **`event.args`** and **`event.result`**.

2. In most cases the function should place its own algorithm into the event's default callback.
   This allows event listeners to control the event-stack with **`event.defaultFunction()`** and **`event.preventDefault()`**.

3. The related event emitter as well as event listeners should access arguments exclusively via **`event.args`**.

4. Event listeners should preferably use **`event.preventDefault()`** over **`event.defaultFunction()`** to allow other listeners equal control over the event-stack.


Transition to event emitter
---------------------------
```ts
class Example {
    public records: Record<string, number> = {};
    public get(id: string): (number|undefined) {
        const records = this.records,
            numberById = (key: string): boolean => (
                key === id && records[key] > 0
            );

        let ret: (number|undefined);

        if (id) {
            ret = find(records, numberById);
        }

        return ret;
    }
}

// ... becomes ....

class Example {
    public records: Record<string, number> = {};
    public get(id: string): (number|undefined) {
        const records = this.records,
            e = {
                args: { id },
                result: void 0 as (number|undefined)
            };

        fireEvent(this, 'get', e, (e): void => {
            const numberById = (key: string): boolean => (
                key === e.args.id && records[key] > 0
            );

            if (e.args.id) {
                e.result = find(records, numberById);
            }
        });

        return e.result;
    }
}
```


Transition from wrap to event listener
--------------------------------------
```ts
function compose(ExampleClass: typeof Example) {
    wrap(ExampleClass, 'get', function (
        this: Example,
        proceed: Function,
        id: number
    ): (number|undefined) {

        if (this instanceof InheritedExample) {
            return proceed.call(this, id);
        }

        const records = this.records;

        let ret: (number|undefined);

        if (id) {
            ret = find(records, (key: string): boolean => (
                key === id && !isNaN(records[key])
            ));
        } else {
            ret = NaN;
        }

        return ret;
    });
}

// ... becomes ...

function compose(ExampleClass: typeof Example) {
    addEvent<ExampleClass, {
        args: { id: string },
        result: (number|undefined)
    }>(ExampleClass, 'get', function (e): void {

        if (this instanceof InheritedExample) {
            // Instead of `e.defaultFunction()` we skip before `e.preventDefault()`
            return;
        }

        const records = this.records;

        if (e.args.id) {
            e.result = find(records, (key: string): boolean => (
                key === e.args.id && !isNaN(records[key])
            ));
        } else {
            e.result = NaN;
        }

        // It prevents replacement of our `e.result` with one by the default function
        e.preventDefault();
    });
}
```