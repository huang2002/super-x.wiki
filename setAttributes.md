# setAttributes

```ts
/**
 * Type of directive handlers
 */type DirectiveHandler = (element: HTMLElement, value: unknown) => void;

/**
 * Map of directives that act as special attributes
 *
 * Built-in directives:
 * - `bind` - Bind the element with a reactive value
 * - `class` - Set the class names using object maps(className -> activeOrNot),
 *     string arrays(falsy items are ignored) or just normal strings
 * - `listeners` - Attach listeners according to the given definition
 *     (`attachListeners` is used internally)
 * - `style` - Set the style of the element using object maps(maybe reactive)
 *     or just normal strings
 * - `ref` - Get the reference of the element by giving
 *     a reactive value to receive the reference
 */const directives: Map<string, DirectiveHandler>;

/**
 * Set some attributes of the element
 * (directives and reactive values are handled automatically)
 * @param element Target element
 * @param attributes Attribute maps
 */const setAttributes: (element: HTMLElement, attributes: object) => void;
```
