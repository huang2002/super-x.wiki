# schedule

```ts
/**
 * Type of schedule callbacks
 */type ScheduleCallback = () => void;

/**
 * Time limitation of each tick
 */let tickLimit: number;

/**
 * Add a callback to the schedule
 * @returns A unique id
 */const setSchedule: (callback: ScheduleCallback) => number;

/**
 * Remove a callback from the schedule
 * @param id The id returned by `setSchedule`
 */const clearSchedule: (id: number) => void;
```
