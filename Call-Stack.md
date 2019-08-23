The Call Stack

Javascript uses the call stack the manage the flow of execution within our code.

Example:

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

The above code will run in the following ordeR:
1. in main call stack / not in function
2. in first (executes console.log)
3. in second (executes console.log)
4. in first (executes console.log)
5. in main call stack / not in function