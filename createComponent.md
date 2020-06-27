# createComponent

```ts
/**
 * Transform a reactive type into corresponding normal type
 * (e.g., `ReactiveValue<number>` -> `number`)
 */type NormalizeReactive<T> = T extends ReactiveValue<infer U> ? U : T extends ReactiveList<infer U> ? readonly U[] : T extends object ? {
    [K in keyof T]: (T[K] extends ReactiveValue<infer U> ? U : T[K] extends ReactiveList<infer U> ? readonly U[] : T[K]);
} : T;

/**
 * Type of internal component objects
 */interface Component<T extends {
    [key: string]: ReactiveValue<any>;
} | ReactiveValue<any>, U extends unknown[], V extends Node> {
    (options: T, ...args: U): V;
    _isComponent: true;
    patch(node: V, options: T): void;
    destroy(node: V): void;
}

/**
 * Create a component factory from a normal function
 * which accepts reactive inputs and outputs the DOM
 * structure of the components. Components are designed
 * to present DOM structures that will be updated partly
 * and frequently, such as list items, which have similar
 * DOM structures but different data. They are specially
 * handled internally so that only necessary(reactive)
 * parts are updated, which improves performance.
 * (Please note that only the first parameter is transformed
 * into reactive value, so if you expect several parameters
 * for the function, pass them as a whole as the first one,
 * or they won't be transformed)
 * @param factory A DOM-structure-producing factory
 * @returns The component factory
 * @example
 * ```js
 * const DataPresenter = X.createComponent(
 *     $data => X.createElement('p', null, $data)
 * );
 * ```
 */const createComponent: <T extends ReactiveValue<any> | {
    [key: string]: ReactiveValue<any>;
}, U extends unknown[], V extends Node>(factory: (options: T, ...args: U) => V) => Component<NormalizeReactive<T>, U, V>;
```
