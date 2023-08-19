You can pass in arguments to your thread by just passing them in the run call!

```js
const addNumbers = Thread( (number1, number2) => {
  return number1 + number2
})

console.log( addNumbers(2, 2) ) // will log 4!
```