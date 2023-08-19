Thread channels let your threads to communicate through each other really easily by targeting a group of threads to broadcast!

```js
const myChannel = Thread.channel()

const thread1 = myChannel(() => { // you could also do myChannel.prepare()
  addEventListener("message", message => { // a web example, check thread communication wiki to learn more about handling messages
    console.log("Got a message: " + message.data)
  })
})

const thread2 = myChannel(() => {

  Thread.broadcastToChannel("Hello!") // this will broadcast to the current channel and its child threads

  Thread.broadcast("hello, everyone!") // this will broadcast to all existing threads

})

thread1.setAutoTermination(false) // so it listens for messages!

await thread1.run()

await thread2.run() // thread1 will log two messages that thread2 sent
```

# Creating child channels

```js
const granddad = Thread.channel()
const dad = granddad.channel()
const son = dad.channel()

son(() => 2 + 2) // or: son.prepare(...)

son.parent === dad // true!
son.parent.parent === granddad // true!
dad.parent === granddad // true!
granddad.parent === Thread // true, the highest parent is the Thread itself
Thread.parent // This will be null
```