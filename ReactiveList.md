# ReactiveList

```ts
/**
 * Type of reactive list mappers
 */type ReactiveListMapper<T, U> = (originalValue: T, $index: ReactiveValue<number>) => U;

/**
 * Type of reactive list events
 */type ReactiveListEvent<T> = {
    type: 'replace';
    index: number;
    value: T;
    callback?: ReactiveGetter<T>;
} | {
    type: 'insert';
    index: number;
    value: T;
} | {
    type: 'push';
    value: T;
} | {
    type: 'delete';
    index: number;
    callback?: ReactiveGetter<T>;
} | {
    type: 'setSync';
    list: readonly T[];
};

/**
 * Class of reactive lists
 */class ReactiveList<T> extends Reactive<readonly T[], ReactiveListEvent<T>> {

    /**
     * Default element tag used in `toElement`
     */
    static defaultTag: string;

    constructor(initialList?: readonly T[]);

    /**
     * The comparing function used internally
     * @default `Utils.isEqual`
     */
    isEqual: (a: unknown, b: unknown) => boolean;

    /**
     * Replace the item at specific index with a new value (asynchronously)
     * @param callback A callback that receives the old item at that index
     */
    replace(index: number | ReactiveValue<number>, value: T, callback?: ReactiveGetter<T>): this;

    /**
     * Insert a new value at the given index (asynchronously)
     */
    insert(index: number | ReactiveValue<number>, value: T): this;

    /**
     * Insert a new value at the first index (asynchronously)
     */
    unshift(value: T): this;

    /**
     * Push a new value to the end of the list (asynchronously)
     */
    push(value: T): this;

    /**
     * Remove specific index from the list (asynchronously)
     * @param callback A callback that receives the deleted item
     */
    delete(index: number | ReactiveValue<number>, callback?: ReactiveGetter<T>): this;

    /**
     * Remove the last item (asynchronously)
     * @param callback A callback that receives the removed item
     */
    pop(callback?: ReactiveGetter<T>): this;

    /**
     * Remove the first item (asynchronously)
     * @param callback A callback that receives the removed item
     */
    shift(callback?: ReactiveGetter<T>): this;

    /**
     * Set the entire list synchronously
     * (this will discard unprocessed asynchronous updates)
     */
    setSync(list: readonly T[]): this;

    update(): void;

    /**
     * Map the reactive list to a single reactive value
     * @param mapper Optional transform function
     */
    toValue(): ReactiveValue<readonly T[]>;
    toValue<U>(mapper?: ReactiveMapper<readonly T[], U>): ReactiveValue<U>;

    /**
     * Link the target element with the reactive list
     * (The content of the target element will be
     * synchronized with the items of the reactive list)
     * @param element Target element
     * @param mapper Optional transform function (default: `Utils.toNode`)
     */
    linkElement(element: HTMLElement, mapper?: ReactiveListMapper<T, Node>): HTMLElement;

    /**
     * Unlink a previously linked element
     */
    unlinkElement(element: HTMLElement): this;

    /**
     * Map the reactive list to an automatically synchronized element
     * @param tag The tag of the result element
     * @param attributes Optional attributes for the result element
     * @param mapper Optional transform function
     * @returns An automatically synchronized element
     * @example
     * ```js
     * const $list = X.toReactive([0, 1, 2]);
     * const ListItem = X.createComponent(
     *     $x => X.createElement('li', null, $x)
     * );
     * const list = $list.toElement('ol', null, ListItem);
     * ```
     */
    toElement(tag?: string, attributes?: object | null, mapper?: ReactiveListMapper<T, Node>): HTMLElement;
}
```
