# API Reference

Here is the API reference for `super-x`. All the APIs can be accessed from the global namespace `X` or imported from the ES module. For example, `X.Value` or `import { Value } from "super-x"`.

(The APIs are explained in [TypeScript](https://www.typescriptlang.org/).）

## TOC

The APIs are divided into several sections:

- [Value](#value)
- [DOM Manipulation](#dom-manipulation)
- [Attributes&Directives](#attributesdirectives)
- [Client-side Routing](#client-side-routing)
- [Component Styleing](#component-styling)
- [Schedule](#schedule)

## Value

`Value` makes it easier to deal with reactive data and it is the base of this lib.

```ts
/**
 * @desc Wrap the given type with `Value`.
 * @example
 * ```ts
 * type T = { foo: number; bar: Value<string>; };
 * type VT = X.Wrap<T>; // { foo: Value<number>; bar: Value<string>; }
 * type U = [string, Value<number>];
 * type VU = X.Wrap<U>; // [Value<string>, Value<number>]
 * ```
 */
type WrapValue<T extends {} = any> = {
    [K in keyof T]: T[K] extends Value<any> ? T[K] : Value<T[K]>;
};

/**
 * @desc Unwrap the given type with `Value`.
 * @example
 * ```ts
 * type VT = { foo: Value<number>; bar: string; };
 * type T = X.Unwrap<VT>; // { foo: number; bar: string; }
 * type VU = [Value<string>, number];
 * type U = X.Unwrap<VU>; // [string, number]
 * ```
 */
type UnwrapValue<T = any> = {
    [K in keyof T]: T[K] extends Value<infer U> ? U : T[K];
};

/**
 * @desc The type of value listeners which receives the new value and the old one.
 */
type ValueListener<T = unknown> = (this: Value<T>, newValue: T, oldValue: T) => void;

/**
 * @desc The type of callbacks that will be invoked when the value instance is destroyed.
 */
type ValueDestroyCallback = () => void;

/**
 * @desc The type of value composers that create new value from given dependencies.
 * @param arg The unwrapped dependencies.
 */
type ValueComposer<T extends {} = any, U = unknown> = (this: void, arg: UnwrapValue<T>) => U;

/**
 * @desc The type of `value.toNodes` callbacks.
 */
type ValueToNodesCallback<T = unknown> = (
    this: Value<T>, value: T, parentNode: Node, record?: Node[]
) => Node | Node[];

/**
 * @desc The class of reactive data.
 */
class Value<T = unknown> {

    /**
     * @desc A comparing method used internally. (Default: `Object.is`)
     */
    static compare: (value1: any, value2: any) => boolean;

    /**
     * @desc Create a new instance with the given initial value.
     */
    static of<T>(initialValue: T): Value<T>;

    /**
     * @desc Wrap the given object with `Value`.
     * @example
    * ```js
    * const o1 = { foo: 233, bar: X.Value.of('hi') };
    * const o2 = await X.Value.wrap(o1); // { foo: Value<number>; bar: Value<string>; }
    * const o3 = ['hello', X.Value.of(666)];
    * const o4 = await X.Value.wrap(o3); // [Value<string>, Value<number>]
    * ```
     */
    static wrap<T extends {} = any>(values: T): WrapValue<T>;

    /**
     * @desc Unwrap the given object with `Value` asynchronously to get the latest data.
     * @example
    * ```js
    * const o1 = { foo: X.Value.of(2019), bar: 'hei' };
    * const o2 = await X.Value.wrap(o1); // { foo: 2019, bar: 'hei' }
    * const o3 = [X.Value.of('ha'), 1011];
    * const o4 = await X.Value.wrap(o3); // ['ha', 1011]
    * ```
     */
    static unwrap<T = any>(values: T): Promise<UnwrapValue<T>>;

    /**
     * @desc Unwrap the given object with `Value` synchronously to get current data.
     * @example
    * ```js
    * const o1 = { foo: X.Value.of(2017), bar: 'sh' };
    * const o2 = X.Value.wrapSync(o1); // { foo: 2017, bar: 'sh' }
    * const o3 = [X.Value.of('cn'), 2020];
    * const o4 = X.Value.wrapSync(o3); // ['cn', 2020]
    * ```
     */
    static unwrapSync<T = any>(values: T): UnwrapValue<T>;

    /**
     * @desc Create a new `Value` instance from given dependencies that updates asynchronously.
     * @example
     * ```js
     * const dependencies = {
     *     foo: 'Hello, world!',
     *     bar: X.Value.of(32767),
     * };
     * const newValue = await X.Value.compose(
     *     dependencies,
     *     deps => `${deps.foo} * ${deps.bar}`
     * );
     * ```
     */
    static compose<T extends {} = any, U = unknown>(
        components: T,
        composer: ValueComposer<T, U>
    ): Promise<Value<U>>;

    /**
     * @desc Create a new `Value` instance from given dependencies that updates synchronously.
     * @example
     * ```js
     * const dependencies = {
     *     foo: 'I love js!',
     *     bar: X.Value.of(Infinity),
     * };
     * const newValue = X.Value.composeSync(
     *     dependencies,
     *     deps => `${deps.foo} * ${deps.bar}`
     * );
     * ```
     */
    static composeSync<T extends {} = any, U = unknown>(
        components: T,
        composer: ValueComposer<T, U>
    ): Value<U>;

    /**
     * @desc Create a new `Value` instance that joins the given components and updates asynchronously.
     * @example
     * ```js
     * const color = X.Value.of('blue');
     * const style = await X.Value.joinSync(['color', color], ':');
     * ```
     */
    static join(components: any[], separator?: string): Promise<Value<string>>;

    /**
     * @desc Create a new `Value` instance that joins the given components and updates synchronously.
     * @example
     * ```js
     * const fontSize = X.Value.of(16);
     * const style = X.Value.join(['font-size:', fontSize, 'px']);
     * ```
     */
    static joinSync(components: any[], separator?: string): Value<string>;

    /**
     * @desc The default transform function used by `toNodes`.
     * (The default one will convert strings and numbers into text nodes and preserve native nodes,
     * and arrays will be expanded with their elements transformed.)
     */
    static defaultNodeTransform: ValueToNodesCallback;

    /**
     * @desc The constructor that receives the initial value.
     */
    constructor(initialValue: T);

    /**
     * @desc The active property tells whether the instance hasn't been destroyed.
     */
    get active(): boolean;

    /**
     * @desc Destroy the instance. That is, remove all listeners and callbacks and stop updating.
     */
    destroy(): this;

    /**
     * @desc Get the latest value.
     */
    get(): Promise<T>;

    /**
     * @desc Get current value.
     */
    getSync(): T;

    /**
     * @desc Set the value of the instance asynchronously.
     * @param callback A pure function that receives the old value and returns new one.
     * @param force An optional flag that asserts the new value is different to the old one.
     */
    set(callback: (oldValue: T) => T, force?: boolean): this;

    /**
     * @desc Set the value of the instance synchronously. (This will clear
     * all current asynchronous setters and emit the new value immediately.)
     * @param newValue The new value.
     * @param force An optional flag that asserts the new value is different to the old one.
     */
    setSync(newValue: T, force?: boolean): this;

    /**
     * @desc Update the value immediately, including invoking setters and emitting new value.
     * (By default, updates will be automatically managed by an internal schedule.)
     */
    update(): this;

    /**
     * @desc Add a listener to the instance which will be invoked when the value changes.
     */
    addListener(listener: ValueListener<T>): this;

    /**
     * @desc Remove a listener from the instance.
     */
    removeListener(listener: ValueListener<T>): this;

    /**
     * @desc Add the callback to the instance that will be invoked during destruction.
     */
    addDestroyCallback(callback: ValueDestroyCallback): this;

    /**
     * @desc Remove a destruction callback from the instance.
     */
    removeDestroyCallback(callback: ValueDestroyCallback): this;

    /**
     * @desc Map to a new `Value` instance that updates asynchronously.
     * @example
     * ```js
     * const x = X.Value.of(1);
     * const doubledX = await x.map(v => v * 2);
     * ```
     */
    map<U = unknown>(callback: (this: this, value: T) => U): Promise<Value<U>>;

    /**
     * @desc Map to a new `Value` instance that updates synchronously.
     * @example
     * ```js
     * const x = X.Value.of(1);
     * const doubledX = x.mapSync(v => v * 2);
     * ```
     */
    mapSync<U = unknown>(callback: (this: this, value: T) => U): Value<U>;

    /**
     * @desc Map to a text node. (The text node will update synchronously.)
     */
    toTextNode(transform?: (this: this, value: T) => string): Text;

    /**
     * @desc Map to a node or some nodes which will update synchronously.
     * (This is usually invoked internally.)
     */
    toNodes(parentNode: Node, transform?: ValueToNodesCallback<T> | null, record?: Node[]): Node[];

}
```

## DOM Manipulation

These are some helpers that help you do DOM manipulations. (`createElement` may be the most used one.)

Many helpers here accept value of any type as nodes because they will use the `toNode` helper to convert given value into nodes following the rules below:

1. Node instances are preserved;
2. Strings and numbers are converted into corresponding text nodes;
3. Arrays are converted into document fragments;
4. Other value results in empty text nodes.

```ts
/**
 * @desc Create a document fragment containing the given children.
 * @param nodes The child nodes to contain in the fragment. (See rules above.)
 */
function createFragment(nodes: any[]): DocumentFragment;

/**
 * @desc Convert the given value into a node. (See rules above except the 3rd one.)
 */
function toNode(value: any): Node;

/**
 * @desc Append a child node to the parent node. (See rules above.)
 */
function appendChild(parentNode: Node, childNode: any): Node;

/**
 * @desc Append child nodes to the parent node. (See rules above.)
 */
function appendChildren(parentNode: Node, childNodes: any[]): Node;

/**
 * @desc Replace the old nodes in the parent nodes with new ones. (See rules above.)
 */
function replaceChildren(parentNode: Node, newNodes: Node[], oldNodes: Node[]): Node;

/**
 * @desc Create an HTML element. (The `xmlns` attribute can be used to specify the namespace.)
 * @param tag The tag name of the element to create.
 * @param attributes The attributes of the element. (Attribute setters
 * and directives will be handled automatically.)
 * @param childNodes The children of the element. (See rules above.)
 */
function createElement(tag: string, attributes?: object | null, ...childNodes: any[]): HTMLElement;

/**
 * @desc Create a placeholder node and update it when the state of the promise changes.
 * @param promise A promise that resolves with the content to replace the placeholder with.
 * @param loadingMsg The loading content to show before the promise is solved. (Default: empty)
 * @param onRejected The callback that is invoked on rejection and returns the error message
 * to display. (If omitted, nothing will be displayed.)
 * @example
 * ```js
 * const timer = X.createPlaceholder(
 *     new Promise(resolve => setTimeout(resolve, 10e3, '10 seconds!')),
 *     'Waiting...',
 *     'Oops! Something goes wrong with the timer...'
 * );
 * ```
 */
function createPlaceholder(
    promise: PromiseLike<any>,
    loadingMsg?: unknown,
    onRejected?: (reason: unknown) => unknown
): Value<unknown>;
```

## Attributes&Directives

These are some helpers that help you deal with attributes and directives.

An attribute will be set on elements as is until there is a corresponding setter in `attributeSetters` or there is such a directive defined in `directives`.

```ts
/**
 * @desc The type of attribute setters.
 */
type AttributeSetter = (element: Element, value: any) => void

/**
 * @desc Update the version record of the specific attribute and returns the latest version.
 */
function updateVersion(element: Element, attributeName: string): string

/**
 * @desc A map that records the special attribute setters. (Built-in setters are listed below.)
 */
const attributeSetters: Map<string | symbol, AttributeSetter>

/**
 * @desc The type of input-like elements.
 */
interface InputElement extends Element {
    value: string;
}

/**
 * @desc The type of directive handlers.
 */
type DirectiveHandler = (element: Element, value: any) => void

/**
 * @desc Get the input event to listen on according to the given element.
 * (Can be set to a custom one to modify the listening behaviour.)
 */
function getInputEvent(element: InputElement): string;

/**
 * @desc Bind the given element and value instance. (Their value will be synchronized asynchronously.)
 * @returns The element given in parameter. (for convenience)
 */
function bind(element: InputElement, $value: Value<unknown>): InputElement;

/**
 * @desc Bind the given element and value instance. (Their value will be synchronized synchronously.)
 * @returns The element given in parameter. (for convenience)
 */
function bindSync(element: InputElement, $value: Value<unknown>): InputElement;

/**
 * @desc The type of listener maps.
 */
interface Listeners {
    [event: string]: EventListener | [EventListener, EventListenerOptions | boolean];
}

/**
 * @desc Add some event listeners to the event target.
 */
function addEventListeners(eventTarget: EventTarget, listeners: Listeners): void;

/**
 * @desc A map that records the directive handlers. (Built-in directives are listed below.)
 */
const directives: Map<string | symbol, DirectiveSetter>;

/**
 * @desc Set a specific attribute on the element. (Setters and directives will be handled automatically.)
 */
function setAttribute(element: Element, name: string, value: any): Element;

/**
 * @desc Set some attributes on the element. (Setters and directives will be handled automatically.)
 */
function setAttributes<T extends {}>(element: Element, attributes: T): Element;
```

### built-in attribute setters

- `style` - Set the style of the element by giving either a string or an object.
- `class` - Set the class name list of the element by giving a string or one of the following:
    - An array describing the class list. (Any falsy value will be ignored.)
    - An array describing the class names. (Every key whose corresponding value is not falsy will be adopted as a class name.)
- `html` - Directly set the `innerHTML` property of the element. (This is DANGEROUS, so use it carefully.)

### built-in directives

- `bind` - Bind the element with the given `Value` instance using helper `bind`.
- `bindSync` - Bind the element with the given `Value` instance using helper `bindSync`.
- `listeners` - Add given listeners to the element using helper `addEventListeners`.
- `history` - Intercept `click` events and act like a link that operates the given history. (Use `href` attribute to indicate the target, or use `back`/`forward` attribute to define the action.)

### Difference

Special attributes and directives are identical, but there is a key difference between them: when you pass a `Value` instance as an attribute, its inner value will be passed to the setter and the setter will be automatically re-invoked when the inner value changes; but when you pass a `Value` instance as a directive, it will be directly given to the directive handler.

## Client-side Routing

These are some helpers that help you deal with client-side routing.

```ts
/**
 * @desc The type of history-like objects.
 */
interface HistoryLike<T extends string = string> extends Value<T> {

    /**
     * @desc Go back to the previous path if available.
     */
    back(): void;

    /**
     * @desc Go forward to the next path if available.
     */
    forward(): void;

}

/**
 * @desc Create a history object. (The history is stored internally.)
 * @param init The initial path.
 */
function createHistory<T extends string = string>(init: T): HistoryLike<T>;

/**
 * @desc Get the history object that depends on `window.history`.
 */
function getHistory(): HistoryLike<string>;

/**
 * @desc Get the history object that depends on hashbang.
 * (That is, it uses the hash to route.)
 * @param init The optional initial path which will be adopted
 * if there is no valid hashbang at present.
 */
function getHashbang(init?: string | undefined): HistoryLike<string>;

/**
 * @desc The type of route callbacks each of which returns the content of the route.
 */
type RouteCallback<T extends string = string> = ($history: HistoryLike<T>) => any;

/**
 * @desc The type of route renderers each of which renders the route.
 */
type RouteRenderer<T extends string = string> = (matched: boolean, $history: HistoryLike<T>) => any;

/**
 * @desc The type of route declarations.
 */
interface RouteDeclaration<T extends string = string> {

    /**
     * @desc The path to test.
     */
    path?: T;

    /**
     * @desc Whether the route should only be matched when the target path is
     * exactly equal to the testing path. (By default, it will be matched
     * as long as the target path is started with the testing one.)
     */
    exact?: boolean;

    /**
     * @desc The regular expression pattern to test.
     * (Superior to `path` and `exact`.)
     */
    pattern?: RegExp;

    /**
     * @desc The route callback to use when matched.
     */
    use?: RouteCallback<T>;

    /**
     * @desc The renderer of the route.
     */
    render?: RouteRenderer<T>;

}

/**
 * @desc Create a router.
 * @param init Either an initial path or the history object to use.
 * (If the given value is not a history object, one will be created internally
 * using `createHistory` and the given value will be adopted as the initial path.)
 */
function createRouter<T extends string = string>(init: T | HistoryLike<T>, routes: RouteDeclaration<T>[]): Value<any[]>;
```

### Client-side Routing Example

```js
const Foo = $history => X.createElement('a', { href: '/bar', history: $history }, 'bar'),
    Bar = $history => X.createElement('a', { back: '', history: $history }, 'back'),
    $hashbang = X.getHashbang('/foo');
X.appendChild(
    document.body,
    X.createRouter($hashbang, [
        { path: '/foo', exact: true, use: Foo },
        { path: '/bar', exact: true, use: Bar },
    ])
);
```

## Component Styling

There are some helpers that help you deal with component styling.

```ts
/**
 * @desc The type of style property objects.
 * ```
 */
interface StyleProperties {
    [name: string]: string | Value<string>;
}

/**
 * @desc The type of style objects.
 */
interface Style {
    [outerKey: string]: StyleProperties | {
        [innerKey: string]: StyleProperties;
    };
}

/**
 * @desc The default pattern of class name placeholders. (Default: `/_/g`)
 */
let defaultClassPlaceholder: RegExp;

/**
 * @desc The type of style content objects.
 */
type StyleContent = (string | Value<string>)[];

/**
 * @desc Create a style content object from the given style object.
 */
function createStyleContent(style: Style): StyleContent;
function createStyleContent(style: Style, placeholder: RegExp, className: string): StyleContent;

/**
 * @desc Create a class name. (The default function returns a unique class name on each call.)
 */
function createClassName(): string;

/**
 * @desc Create a new style class and get its name.
 * @example
 * ```js
 * // Here a unique class name is returned and placeholders are replaced with it.
 * const MY_WRAPPER_CLASS = X.createStyleClass({
 *     _: {
 *         color: '#000',
 *         'text-shadow': '0 1px 0 #FFF',
 *     },
 *     '_:hover': {
 *         color: '#444',
 *     },
 * });
 * function MyWrapper(children) {
 *     return X.createElement('div', { class: MY_WRAPPER_CLASS }, children);
 * }
 * ```
 */
function createStyleClass(style: Style, placeholder?: RegExp, className?: string): string;

/**
 * @desc Add some global style.
 * @example
 * ```js
 * X.addStyle({
 *     '.foo': {
 *         color: '#222',
 *     },
 * });
 * ```
 */
function addStyle(style: Style): void;
```

## Schedule

These are some helpers that let you access the internal schedule.

```ts
/**
 * @desc The tick function to use internally. (Default: `requestAnimationFrame`)
 */
function tick(callback: () => void): void;

/**
 * @desc The tick limit indicates how much time a tick can take for most.
 * (Remaining updating operations will be put off and be handled next tick.)
 */
let tickLimit: number;

/**
 * @desc Do the updating operations. (By default, this will be automatically invoked
 * by internal schedule, but you can also invoke it manually if needed.)
 */
const update: () => void;

/**
 * @desc The type of schedule callbacks.
 */
type ScheduleCallback = () => void;

/**
 * @desc Add a callback to the schedule. (Before the callback
 * is invoked or removed, duplicated adding will have no effect.)
 */
function addSchedule(callback: ScheduleCallback): void;

/**
 * @desc Remove a callback from the schedule.
 */
function removeSchedule(callback: ScheduleCallback): void;
```
