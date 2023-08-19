After importing/requiring the Thread function you can create a Thread like this:

```js
const myThread = Thread(() => {
  console.log("Hello! I am from the thread!");
});
```

Optionally you can use the `new` keyword or `.prepare` function like this:

```js
const myThread = new Thread(() => {

});

// or like this:

const myThread = Thread.prepare(() => {

});
```

After creating your thread you can run it by using the `.run` function or by just simply calling the thread:

```js
myThread.run();

// or just simply call it:
myThread();
```