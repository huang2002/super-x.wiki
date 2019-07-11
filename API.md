# API Reference

Here is the API reference for `hyper-x`. All the APIs can be accessed from the global namespace `X` or imported from the ES module. For example, `X.Value` or `import { Value } from "hyper-x"`.

(The APIs are explained in [TypeScript](https://www.typescriptlang.org/).）

## TOC

The APIs are divided into several sections:

- [Value](#value)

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
    static defaultNodeTransform(value: any): Node | Node[];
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
     * @desc Map to a node or some nodes. (The node(s) will update synchronously.)
     */
    toNodes(transform?: (this: this, value: T) => Node | Node[]): Node[];
}
```
