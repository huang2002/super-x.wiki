# toReactive

```ts
/**
 * Make a type reactive
 * (e.g., `number[]` -> `ReactiveList<number>`)
 */type ToReactive<T> = T extends (infer U)[] ? ReactiveList<U> : (T extends object ? (T extends Function ? ReactiveValue<T> : {
    [K in keyof T]: ReactiveValue<T[K]>;
}) : ReactiveValue<T>);

/**
 * Create a reactive wrapper from the given value
 */const toReactive: <T>(value: T) => ToReactive<T>;
```
