# attachListeners

```ts
/**
 * Type of listener object definition
 */interface ListenerObject {
    listener: EventListener;
    options: EventListenerOptions | boolean;
}

/**
 * Type of definition of listeners
 * (object maps, eventName -> listener)
 */interface ListenerMap {
    [key: string]: EventListener | ListenerObject;
}

/**
 * Attach specific event listeners to the event target
 * @param target Event target
 * @param listeners Event listeners
 */const attachListeners: (target: EventTarget, listeners: ListenerMap) => void;
```
