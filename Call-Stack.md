# The Call Stack

Javascript uses the call stack the manage the flow of execution within our code (function hierarchy and execution order). At the very basic level, we can think of it as last in first out (LIFO method).

### Example:

// Call stack example

`function first () {`
    `console.log("running first");`
    `second();`
    `console.log("finished");`
`}`

`function second() {`
    `console.log("running second");`
`}`

`first();`

The above code will run in the following order:
1. in main call stack / not in function
2. in first (executes console.log)
3. in second (executes console.log)
4. in first (executes console.log)
5. in main call stack / not in function


### Stack Overflow

Stack overflow occurs when you have a recursive function that does not have an exit point (a recursive function is one that calls itself). The browser will run until the browser throws a “Maximum call size exceeded”. 