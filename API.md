# API Reference

Here is the API reference for `super-x`. All the APIs can either be accessed in the global namespace `X` or be imported from the ES module. For example, `X.createElement` or `import { createElement } from "super-x"`.

(The APIs are explained in [TypeScript](https://www.typescriptlang.org/).)

## TOC

The APIs are divided into several sections:

- [Reactive Data Proxies](#reactive-data-proxies)
- [DOM Manipulation](#dom-manipulation)
- [Attributes and Directives](#attributes-and-directives)
- [Component Styling](#component-styling)
- [Utils](#utils)
- [Schedule](#schedule)

## Reactive Data Proxies

Mix these reactive data proxies in your UI declaration, and your UIs will become reactive.

```ts
/**
 * @desc the type of reactive getting callbacks
 */
type ReactiveGetter<T> = (currentValue: Readonly<T>) => void;

/**
 * @desc the type of reactive watchers
 */
type ReactiveWatcher<T> = (action: T) => void;

/**
 * @desc the type of reactive mappers
 * @returns a new value
 */
type ReactiveMapper<T, U> = (originalValue: T) => U;

/**
 * @desc the base class of reactive data proxies
 * @param T the data type
 * @param U the type of events passed to watchers
 */
abstract class Reactive<T, U> {

    /**
     * @desc the constructor
     * @param initialValue the initial value
     */
    constructor(initialValue: T);

    /**
     * @desc the current value (may not be the latest)
     */
    current: T;

    /**
     * @desc protected properties/methods which will be needed
     * when you are implementing your own reactive proxies
     */
    protected _getters: ReactiveGetter<T>[];
    protected _watchers: ReactiveWatcher<U>[];
    protected _setSchedule(): void;

    /**
     * @desc get the latest value (by passing a callback to receive it)
     */
    get(getter: ReactiveGetter<T>): this;

    /**
     * @desc remove a getter
     */
    unget(getter: ReactiveGetter<T>): this;

    /**
     * @desc add a watcher to subscribe to the changes
     */
    watch(watcher: ReactiveWatcher<U>): this;

    /**
     * @desc remove a watcher
     */
    unwatch(watcher: ReactiveWatcher<U>): this;

    /**
     * @desc an abstract updating method that
     * updates the proxy (usually used internally)
     */
    abstract update(): void;

}

/**
 * @desc the type of reactive value setters
 * @returns a new value
 */
type ReactiveValueSetter<T> = (currentValue: T) => T;

/**
 * @desc the type of reactive value bindings (used internally)
 */
interface ReactiveValueBinding<T> {
    event: string;
    listener: (event: Event) => void;
    watcher: ReactiveWatcher<T>;
}

/**
 * @desc the class of reactive value proxies
 * @param T the type of the value
 */
class ReactiveValue<T> extends Reactive<T, T> {

    /**
     * @desc get the name of the event to bind
     * @param element the target element
     * @returns the event name
     */
    static getBindingEvent(element: HTMLElement): string;

    /**
     * @desc used internally to compare values (you can
     * override this method if needed)
     * @default `Utils.isEqual`
     */
    isEqual: (a: unknown, b: unknown) => boolean;

    /**
     * @desc update the value by giving a setter that
     * receives the old value and returns a new one
     */
    set(setter: ReactiveValueSetter<T>): this;

    /**
     * @desc update the value synchronously (this will
     * clear the setters that haven't been invoked)
     */
    setSync(value: T): this;

    /**
     * @desc update the proxy (usually used internally)
     */
    update(): void;

    /**
     * @desc map the reactive value to a new one which
     * responds to the changes on current proxy until
     * the `unlinkOrigin` method is invoked on that proxy
     * @returns a new reactive value proxy
     */
    map<U>(mapper: ReactiveMapper<T, U>): ReactiveValue<U>;

    /**
     * @desc link with an original reactive proxy
     */
    linkOrigin<T>(origin: Reactive<any, T>, watcher: ReactiveWatcher<T>): this;

    /**
     * @desc unlink with the original reactive proxy
     */
    unlinkOrigin(): this;

    /**
     * @desc link the property of given object with this proxy
     * (that is, the property will be synchronized with the value)
     * @param target the object target
     * @param mapper an optional mapper that transforms the value
     * @returns the target object
     */
    link<U, V>(target: U, key: keyof U, mapper?: ReactiveMapper<T, V>): U;

    /**
     * @desc unlink the property of given object with this proxy
     */
    unlink<U>(target: U, key: keyof U): this;

    /**
     * @desc create a linked text (it is recommended to use
     * this method explicitly when you are declaring reactive
     * text nodes because this may improve the performance
     * by avoiding unnecessary node replacement)
     * @example
     * ```js
     * const $title = new X.ReactiveValue('foo');
     * document.body.appendChild(
     *     h('h1', null, $title.toText())
     * );
     * ```
     * @param mapper an optional string mapper
     * @returns a linked text
     */
    toText(mapper?: ReactiveMapper<T, string>): Text;

    /**
     * @desc link a node with this reactive value (that is,
     * the node will be updated when this reactive value
     * changes until `unlinkNode` is invoked to undo this)
     * @param node the node to link
     * @param mapper an optional mapper that transforms
     * the value into a node (default: `Utils.toNode`)
     * @returns the given node
     */
    linkNode(node: Node, mapper?: ReactiveMapper<T, Node>): Node;

    /**
     * @desc unlink the node with this proxy
     */
    unlinkNode(node: Node): this;

    /**
     * @desc create a linked node
     * @param mapper an optional mapper that transforms
     * the value into a node (default: `Utils.toNode`)
     * @returns a linked node
     */
    toNode(mapper?: ReactiveMapper<T, Node>): Node;

    /**
     * @desc bind this proxy with an input-like element
     */
    bind(element: HTMLElement): this;

    /**
     * @desc unbind this proxy with the given element
     */
    unbind(element: HTMLElement): this;

}

/**
 * @desc the type of reactive list mappers
 * @returns a new item
 */
type ReactiveListMapper<T, U> = (originalValue: T, $index: ReactiveValue<number>) => U;

/**
 * @desc the type of reactive list events
 */
type ReactiveListEvent<T> =
    { type: 'replace', index: number, value: T, callback?: ReactiveGetter<T> } |
    { type: 'insert', index: number, value: T } |
    { type: 'push', value: T } | { type: 'delete', index: number, callback?: ReactiveGetter<T> } |
    { type: 'setSync', list: readonly T[] };

/**
 * @desc the class of reactive list proxies
 * @param T the type of list items
 */
class ReactiveList<T> extends Reactive<readonly T[], ReactiveListEvent<T>> {

    /**
     * @desc the default tag to be used by `toElement` (default: 'ul')
     */
    static defaultTag: string;

    /**
     * @desc the constructor
     * @param initialList the initial list (default: [])
     */
    constructor(initialList?: readonly T[]);

    /**
     * @desc used internally to compare values (you can
     * override this method if needed)
     * @default `Utils.isEqual`
     */
    isEqual: (a: unknown, b: unknown) => boolean;

    /**
     * @desc replace the item at the given index (when the index
     * is a `ReactiveValue` instance, its value when the operation
     * is processing will be adopted)
     * @param callback an optional callback which
     * receives the item being replaced
     */
    replace(index: number | ReactiveValue<number>, value: T, callback?: ReactiveGetter<T>): this;

    /**
     * @desc insert an item before the given index (when the index
     * is a `ReactiveValue` instance, its value when the operation
     * is processing will be adopted)
     */
    insert(index: number | ReactiveValue<number>, value: T): this;

    /**
     * @desc insert an item before the first item
     */
    unshift(value: T): this;

    /**
     * @desc push an item to the end of the list
     */
    push(value: T): this;

    /**
     * @desc delete the item at the given index (when the index
     * is a `ReactiveValue` instance, its value when the operation
     * is processing will be adopted)
     * @param callback an optional callback which
     * receives the item being deleted
     */
    delete(index: number | ReactiveValue<number>, callback?: ReactiveGetter<T>): this;

    /**
     * @desc delete the last item in the list
     * @param callback an optional callback which
     * receives the item being popped
     */
    pop(callback?: ReactiveGetter<T>): this;

    /**
     * @desc delete the first item in the list
     * @param callback an optional callback which
     * receives the item being shifted
     */
    shift(callback?: ReactiveGetter<T>): this;

    /**
     * @desc set the whole list synchronously (this will
     * clear the setters that haven't been invoked)
     */
    setSync(list: readonly T[]): this;

    /**
     * @desc update this proxy (usually used internally)
     */
    update(): void;

    /**
     * @desc map the reactive list to a reactive value proxy
     * which responds to the changes on current proxy until
     * the `unlinkOrigin` method is invoked on that proxy
     * @param mapper an optional mapper that transforms the value
     */
    toValue(): ReactiveValue<readonly T[]>;
    toValue<U>(mapper?: ReactiveMapper<readonly T[], U>): ReactiveValue<U>;

    /**
     * @desc link this proxy with an element (that is,
     * sync the children of the element with the items
     * in the list)
     * @param element an element
     * @param mapper an optional mapper that transforms
     * the list items into nodes (deafult: `Utils.toNode`)
     * @returns the given element
     */
    linkElement(element: HTMLElement, mapper?: ReactiveListMapper<T, Node>): HTMLElement;

    /**
     * @desc unlink this proxy with the given element
     */
    unlinkElement(element: HTMLElement): this;

    /**
     * @desc create a linked element
     * @param tag the tag name of the element
     * @param mapper an optional mapper (please note that
     * the mapper shouldn't return a document fragment
     * because that can cause element replacing issues)
     * @returns a linked element
     */
    toElement(tag?: string, mapper?: ReactiveListMapper<T, Node>): HTMLElement;

}

/**
 * @desc transform a type into a reactive one
 * (see rules of `toReactive`)
 */
type ToReactive<T> = T extends (infer U)[] ? (
    ReactiveList<U>
) : (
    T extends object ? (
        { [K in keyof T]: ReactiveValue<T[K]>; }
    ) : (
        ReactiveValue<T>
    )
);

/**
 * @desc transform a value into a reactive one
 * according to the rules:
 * 1. if it is an array, return a `ReactiveList` instance
 * initialized with the value;
 * 2. if it is an object, map it to another object whose
 * values are `ReactiveValue` instances;
 * 3. otherwise, return a `ReactiveValue` instance of the value.
 */
function toReactive<T>(value: T): ToReactive<T>;
```

## DOM Manipulation

Here are some helpers that help you manipulate DOMs.

```ts
/**
 * @desc create an HTML element
 * @param tag the tag name of the element
 * @param attributes the attributes (directives will be handled
 * automatically; see `Directives` section for more information)
 * @param children all the remaining parameters will be transformed
 * into nodes (using `Utils.toNode`) and be appended to the element
 * @returns the HTML element created
 */
function createElement(tag: string, attributes?: object | null, ...children: unknown[]): HTMLElement;

/**
 * @desc the type of listener objects
 */
interface ListenerObject {
    listener: EventListener;
    options: EventListenerOptions | boolean;
}

/**
 * @desc the type of listener maps
 */
interface ListenerMap {
    [key: string]: EventListener | ListenerObject;
}

/**
 * @desc attach event listeners to the event target
 * @example
 * ```js
 * X.attachListeners(button, {
 *     click() {
 *         // ...
 *     },
 *     mousemove: {
 *         listener() {
 *             // ...
 *         },
 *         options
 *     }
 * });
 * ```
 */
function attachListeners(target: EventTarget, listeners: ListenerMap): void;

/**
 * @desc normalize the reactive type
 */
type NormalizeReactive<T> =
    T extends ReactiveValue<infer U> ? U :
    T extends ReactiveList<infer U> ? readonly U[] :
    T extends object ? {
        [K in keyof T]: (
            T[K] extends ReactiveValue<infer U> ? U :
            T[K] extends ReactiveList<infer U> ? readonly U[] :
            T[K]
        );
    } :
    T;

/**
 * @desc type of components (see `createComponent`)
 */
interface Component<
    T extends { [key: string]: ReactiveValue<any>; } | ReactiveValue<any>,
    U extends unknown[],
    V extends Node
> {
    (options: T, ...args: U): V;
    _isComponent: true;
    patch(node: V, options: T): void;
    destroy(node: V): void;
}

/**
 * @desc create a component (a component is a special function
 * that transforms its arguments, passes them to `factory` and
 * returns what it returns; more specifically speaking, its
 * arguments are passed to `factory` as is except that the first
 * one will be transformed by `toReactive`; internally, components
 * are handled specially by updating their corresponding nodes
 * through `patch` and `destroy` methods on them)
 * @example
 * ```js
 * const $list = X.toReactive([
 *     { content: 'foo' },
 *     { content: 'bar' },
 *     // ...
 * ]);
 * const ListItem = X.createComponent(($item, $index) =>
 *     h('li', null,
 *         $index.toText(index => `#${index} `),
 *         $item.content.toText()
 *     )
 * );
 * document.appendChild(
 *     $list.toElement('ul', null, ListItem)
 * );
 * ```
 * @param factory the factory function
 */
function createComponent<
    T extends ReactiveValue<any> | { [key: string]: ReactiveValue<any>; },
    U extends unknown[],
    V extends Node
>(
    factory: (options: T, ...args: U) => V
): Component<NormalizeReactive<T>, U, V>;
```

## Attributes and  Directives

When you use `setAttributes` to set element attributes, `ReactiveValue` instances are accepted and `reactiveValue.link` is invoked to make the attribute reactive. Moreover, attributes can be defined as directives, which are special attributes that triggers specific handlers.

```ts
/**
 * @desc set attributes of the element
 * (`ReactiveValue` instances and directives will be automatically handled)
 */
function setAttributes(element: HTMLElement, attributes: object): void;

/**
 * @desc the type of directive handlers
 */
type DirectiveHandler = (element: HTMLElement, value: unknown) => void;

/**
 * @desc the map of directives and corresponding handlers
 */
const directives: Map<string, DirectiveHandler>;
```

### Built-in Directives

- `bind` - bind the element with the given `ReactiveValue` proxy (using `reactiveValue.bind` internally)
- `class` - set the class list of the element (a string, an array, an object or a `ReactiveValue` instance of these types; falsy values will be ignored)
- `listeners` - attach the event listeners to the element (using `attachListeners` internally)
- `style` - set the style of the element (either a string or an object whose values are strings or `ReactiveValue` instances; note that object keys should be in camel case)
- `ref` - set the value of the given `ReactiveValue` proxy to the element (used to get the element reference elegantly)

## Component Styling

These are some helpers dealing with basic component styling.

```ts
/**
 * @desc the element if the style element used internally
 */
const STYLE_ID: string;

/**
 * @desc the class name prefix
 */
let classPrefix: string;

/**
 * @desc the type of style properties
 */
type StyleProperties = Record<string, string | ReactiveValue<string>>;

/**
 * @desc the type of style class variations
 */
type StyleVariations = Record<string, StyleProperties>;

/**
 * @desc insert a style rule into the style sheet
 * @param selector the selector of the rule
 * @param properties the style properties (both string values
 * and `ReactiveValue` instances with string values are accepted)
 */
function insertStyle(
    selector: string,
    properties: StyleProperties,
    variations?: StyleVariations
): void;

/**
 * @desc create a style class (collision-free)
 * @param properties the style properties (both string values
 * and `ReactiveValue` instances with string values are accepted)
 * @returns a unique class name
 * @example
 * ```js
 * const $titleColor = new X.ReactiveValue('#F00');
 * const titleClass = X.createClass({
 *     font-size: '2.5em',
 *     color: $titleColor
 * });
 * document.body.append(
 *     X.createElement('h1', { class: titleClass }, 'TITLE')
 * );
 * ```
 */
function createClass(properties: StyleProperties, variations?: StyleVariations): string;
```

## Utils

Some utilities are also provided.

```ts
/**
 * @desc the namespace of utils
 */
namespace Utils {

    /**
     * @desc remove the element at the given index in the array
     */
    function removeIndex(array: any[], index: number): void;

    /**
     * @desc insert an element before the given index in the array
     */
    function insertIndex<T>(array: T[], index: number, value: T): void;

    /**
     * @desc create a document fragment from an array (internally
     * use `toNode` to transform the array elements into nodes)
     */
    function createFragment(nodes: unknown[]): DocumentFragment;

    /**
     * @desc transform the given value into a node (see rule below)
     */
    function toNode(value: unknown): Node;

    /**
     * @desc set properties of the given object
     * (`ReactiveValue` instances will be handled properly)
     */
    function setProperties<T extends object>(object: T, properties: Partial<ReactiveObject<T>>): void;

    /**
     * @desc if the value is a `ReactiveValue` instance,
     * invoke its `unlinkOrigin`; otherwise, invoke `unlinkOrigin`
     * on each property that is a `ReactiveValue` instance
     */
    function destroy(value: object): void;

    /**
     * @desc tells whether `a` equals `b` (shallow comparison
     * based on `Object.equal` and `node.isEqualNode`)
     */
    function isEqual(a: unknown, b: unknown): boolean;

}
```

### rules in `Utils.toNode`

1. if the value is of number type, return a text node containing the number;
2. if it is a string, return a text node containing its content;
3. if it is a node, return it as if;
4. if it is an instance of `ReactiveValue`, invoke its `toNode` method and return the result;
5. if it is an instance of `ReactiveList`, invoke its `toElement` method and return the result;
6. otherwise, return an empty text node.

## Schedule

Here are the schedule APIs usually used internally to updating the reactive data proxies.

```ts
/**
 * @desc the type of schedule callbacks
 */
type ScheduleCallback = () => void;

/**
 * @desc the type of schedule items
 */
interface ScheduleItem {
    id: number;
    callback: ScheduleCallback;
}

/**
 * @desc the time limitation of each tick
 */
let tickLimit: number;

/**
 * @desc register a schedule callback
 * @returns the id of the schedule item
 */
function setSchedule(callback: ScheduleCallback): number;

/**
 * @desc remove the schedule matching the given id
 */
function clearSchedule(id: number): void;
```
