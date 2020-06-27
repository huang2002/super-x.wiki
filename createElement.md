# createElement

```ts
/**
 * Create an HTML element and optionally set
 *its attributes and child nodes
 * (Internally, `setAttributes` is used to set
 * attributes so that directives are supported
 * here out of the box)
 * @param tag The tag of the element
 * @param attributes Optional attributes
 * @param children Optional child nodes
 */const createElement: (tag: string, attributes?: object | null | undefined, ...children: unknown[]) => HTMLElement;
```
