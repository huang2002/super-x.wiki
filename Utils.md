# Utils

```ts
/**
 * Type of objects with reactive properties
 */type ReactiveObject<T extends object> = {
    [K in keyof T]: T[K] | ReactiveValue<T[K]>;
};

/**
 * Namespace of utilities
 */namespace Utils {

    /**
     * Remove specific index from the array
     */
    const removeIndex: (array: any[], index: number) => void;

    /**
     * Insert a new value at the given index in the array
     */
    const insertIndex: <T>(array: T[], index: number, value: T) => void;

    /**
     * Create a document fragment from an array of values
     * (`toNode` is used internally to transform the values)
     */
    const createFragment: (nodes: unknown[]) => DocumentFragment;

    /**
     * Convert a value into a node
     * Rules:
     * - numbers/strings - corresponding text nodes
     * - `Node` instances - as is
     * - `ReactiveValue`/`ReactiveList` instances - invoke their
     *     `toNode`/`toElement` and returns the result
     * - others - empty text nodes
     */
    const toNode: (value: unknown) => Node;

    /**
     * Iterate the properties of the object
     * (using `Object.keys` internally)
     */
    const iterate: <T>(object: {
        [key: string]: T;
    }, iterator: (key: string, value: T) => void) => void;

    /**
     * Set some properties of the object
     * (reactive values are handled automatically)
     */
    const setProperties: <T extends object>(object: T, properties: Partial<ReactiveObject<T>>) => void;

    /**
     * Disable a reactive value/list/object (recursively)
     */
    const destroy: (value: object) => void;

    /**
     * Tells whether `a` equals `b` (shallow comparison based on `Object.is`)
     */
    const isEqual: (a: unknown, b: unknown) => boolean;
}
```
