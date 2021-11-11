## Notes
Scripts are called in different threads, meaning some actions like placing blocks, giving items, or teleporting players in game can not be done through scripts normally. This snippet of code, which I like to call "ScheduleHandler", uses `BukkitScheduler` to "link" back into the main server thread to perform actions that do require it.

## Script
```javascript
/**
 * NONE type script
 *
 * ScheduleHandler IS TO MANAGE TASKS THAT CAN'T BE RUN
 * ASYNCHRONOUSLY (giving potion effects, placing blocks,
 * spawning entities, etc).
 *
 * TO IMPORT:
 *   const ScheduleHandler = load(`ScheduleHandler.js`);
 *
 * @author      Expugn
 * @version     0.1
 * @type        NONE
 */
function main() {
    return function (callback, delay = 0) {
        const Bukkit = Java.type("org.bukkit.Bukkit");
        const Runnable = Java.type("java.lang.Runnable");
        const task = Java.extend(Runnable, {
            run: callback
        });

        const scheduler = Bukkit.getScheduler();
        scheduler.runTaskLater(sm.getPlugin(), new task(), delay);
    }
}
main();
```

## Example Usage
```javascript
function main() {
    const ScheduleHandler = load("ScheduleHandler.js");
    ScheduleHandler(() => {
        print("Hello, from the main thread!");
    });
}
```
```javascript
function main() {
    const ScheduleHandler = load("ScheduleHandler.js");
    ScheduleHandler(hello);
    function hello() {
        print("Hello, from the main thread!");
    }
}
```