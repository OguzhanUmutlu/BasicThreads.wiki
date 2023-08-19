After importing/requiring the Thread function you can create a Thread like this:

```js
const myThread = Thread(() => {
  console.log("Hello! I am from the thread!")
})
```

Optionally you can use the `new` keyword or `.prepare` function like this:

```js
const myThread = new Thread(() => {

})

// or like this:

const myThread = Thread.prepare(() => {

})
```

After creating your thread you can run it by using the `.run` function or by just simply calling the thread:

```js
myThread.run()

// or just simply call it:
myThread()
```

To get the returned value from the thread you can use the `await` keyword or `.then` keyword!

```js
myThread.run().then(result => {
  console.log("The result was: " + result)
})

// Or

const result = await myThread.run()

console.log("The result was: " + result)
```

Handy immediate syntax:

```js
const result = await Thread.immediate(() => 2 + 2);
console.log("Got the result! Result is: " + result);
```

You can pass arguments into the immediate syntax too:

```js
const result = await Thread.immediate((a, b) => a + b, 2, 2);
console.log("Got the result! Result is: " + result);
```