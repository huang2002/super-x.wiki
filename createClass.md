# createClass

```ts
/**
 * The id of the stylesheet element used by `super-x`
 */const STYLE_ID = "x-stylesheet";

/**
 * The prefix of classes defined by `super-x`
 */let classPrefix: string;

/**
 * Type of style property definition
 */type StyleProperties = Record<string, string | ReactiveValue<string>>;

/**
 * Type of style variation definition
 */type StyleVariations = Record<string, StyleProperties>;

/**
 * Insert some CSS style definition
 * @param selector CSS selector
 * @param properties Style properties
 * @param variations Optional style variations (e.g., `:hover`)
 * @example
 * ```js
 * X.insertStyle(`.${someClassName}`, {
 *     textAlign: 'center',
 * }, {
 *     ':hover': {
 *         color: 'red',
 *     },
 * });
 * ```
 */const insertStyle: (selector: string, properties: StyleProperties, variations?: Record<string, Record<string, string | ReactiveValue<string>>> | undefined) => void;

/**
 * Create a unique style class
 * @param properties Style properties
 * @param variations Optional style variations
 * @returns A unique class name
 * @example
 * ```js
 * const MY_CLASS_NAME = X.createClass({
 *     textAlign: 'right',
 * }, {
 *     ':hover': {
 *         color: 'blue',
 *     },
 * });
 *
 * const myText = X.createElement('span', {
 *     class: MY_CLASS_NAME,
 * },
 *     'hello'
 * );
 * ```
 */const createClass: (properties: StyleProperties, variations?: Record<string, Record<string, string | ReactiveValue<string>>> | undefined) => string;
```
