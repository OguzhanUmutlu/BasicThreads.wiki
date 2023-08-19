You can define anything you want from numbers, strings to classes and even class instances!

```js
class A {
  number1;
  number2;
  
  myMethod() {
    return this.number1 + this.number2;
  };
}

const a = new A();
a.number1 = 2;
a.number2 = 3;

const thread = Thread(() => {
  return a.myMethod();
});

thread.use({a}); // This is sufficient!

console.log(await thread.run()); // 5
```