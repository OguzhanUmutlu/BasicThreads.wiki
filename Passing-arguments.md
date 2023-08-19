You can pass in arguments to your thread by just passing them in the run call!

```js
const addNumbers = Thread( (number1, number2) => {
  return number1 + number2
})

console.log( await addNumbers(2, 2) ) // will log 4!
```

You can even do this exact thing in one line!

```js
const result = await Thread( (number1, number2) => number1 + number2 )(2, 2) // This will give 4!
```