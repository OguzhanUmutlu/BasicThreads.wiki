# How to terminate the current thread I am in?

You can use the globally defined `close()` function.

# How can I terminate a thread that I can access from the main thread?

You can use the `thread.terminate()` function or the `Thread.terminate(id)` function with the id of the thread.

```js
const thread = Thread(() => while(true) {} ) // a thread that will not stop!

thread.run() // oh no!

thread.terminate() // It has been terminated!
// OR
Thread.terminate(thread.id) // It has been terminated!
```

# How can I prevent it to terminate the thread when it returns something?

You can use the `thread.setAutoTermination(false)` to disable this feature!

```js
const thread = Thread(() => 2 + 2)

thread.setAutoTermination(false)

console.log(await thread.run()) // Logs out 4 but doesn't terminate the thread!
```

# How can I remove a definition?

```js
const a = 10
const thread = Thread(() => a + 1)

thread.define({a})

thread.run()

// oh you don't need/want it to send the variable "a" anymore?

delete thread.definitions.a // done!

thread.run() // a is not defined
```

# How can I disable the feature that allows me to send non-cloneables(things like functions, classes, instances etc.)?

You can use the `thread.setAllowAny(false)` function to disable it.

```js
const thread = Thread(() => {
  // optionally some code here...
})

thread.setAllowAny(false)

thread.run(() => 2 + 2, new ArrayBuffer()) // none of these are cloneable so this will throw an error saying they are not cloneable
```

# How can I know if I'm in the main thread?

You can use the `Thread.isMainThread` property to check if you are in the main thread!

```js
function expensiveFunction () {

  if (Thread.isMainThread) return thread.run()

  for (const i in Array(1000000)) Math.sin(i ** i)

}

const thread = Thread(expensiveFunction)

console.log( await expensiveFunction() ) // It will automatically recognize that you are in a thread and will run the function in a thread!
```