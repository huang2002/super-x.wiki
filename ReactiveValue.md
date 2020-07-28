# ReactiveValue

```ts
/**
 * Type of reactive value setters which receives
 * the old value and returns a new one
 */type ReactiveValueSetter<T> = (currentValue: T) => T;

/**
 * Type of object keys
 */type Key = string | number | symbol;

/**
 * Type of internal reactive link records
 */interface ReactiveLink<T, K extends Key, U> {
    target: Record<K, U>;
    key: K;
    watcher: ReactiveWatcher<T>;
}

/**
 * Type of internal reactive value bindings
 */interface ReactiveValueBinding<T> {
    event: string;
    listener: (event: Event) => void;
    watcher: ReactiveWatcher<T>;
}

/**
 * Class of reactive values
 */class ReactiveValue<T> extends Reactive<T, T> {

    /**
     * Get corresponding input event name of the element
     */
    static getBindingEvent(element: HTMLElement): "change" | "input";

    /**
     * Compose a new reactive value from existing ones
     * @param origins origin reactive values
     * @param composer a function that receives current values
     * of origins and returns a new value
     */
    static compose<T>(origins: ReactiveValue<any>[], composer: ReactiveMapper<unknown[], T>): ReactiveValue<T>;

    /**
     * The comparing function used internally
     */
    isEqual: (a: unknown, b: unknown) => boolean;

    /**
     * Update the value asynchronously
     */
    set(setter: ReactiveValueSetter<T>): this;

    /**
     * Update the value synchronously
     */
    setSync(value: T): this;

    update(): void;

    /**
     * Map the reactive value to another one
     * @param mapper A transform function
     */
    map<U>(mapper: ReactiveMapper<T, U>): ReactiveValue<U>;

    /**
     * Link the origin reactive value(s) (used internally)
     */
    linkOrigins<T>(origins: Reactive<any, T>[], watcher: ReactiveWatcher<T>): this;

    /**
     * Unlink the origin reactive value(s) (used internally)
     */
    unlinkOrigins(): this;

    /**
     * Link the reactive value with specific property
     * of the object so that the property is synchronized
     * when the reactive value changes
     * @param target The target object
     * @param key The key of the property to link
     * @param mapper Optional transform function
     */
    link<U extends Record<K, T>, K extends Key>(target: U, key: K): U;
    link<U extends Record<K, V>, K extends Key, V>(target: U, key: K, mapper?: ReactiveMapper<T, V>): U;

    /**
     * Unlink a previously linked property
     */
    unlink<U>(target: U, key: keyof U): this;

    /**
     * Map the reactive value to a text node
     * @param mapper Optional transform function
     */
    toText(mapper?: ReactiveMapper<T, string>): Text;

    /**
     * Link the reactive value with a node so that
     * the node is synchronized with the reactive value
     * @param node Target node
     * @param mapper Optional transform function (default: `Utils.toNode`)
     */
    linkNode(node: Node, mapper?: ReactiveMapper<T, Node>): Node;

    /**
     * Unlink a previously linked node
     */
    unlinkNode(node: Node): this;

    /**
     * Map the reactive value to a DOM node
     * @param mapper Optional transform function (default: `Utils.toNode`)
     */
    toNode(mapper?: ReactiveMapper<T, Node>): Node;

    /**
     * Bind the reactive value with the input element
     * so that the reactive value is updated when
     * the value of the input element changes
     * (Here input elements refer to any elements
     * that accept input data from users)
     * @param element The input element
     */
    bind(element: HTMLElement): this;

    /**
     * Unbind a previously bound element
     */
    unbind(element: HTMLElement): this;
}
```
