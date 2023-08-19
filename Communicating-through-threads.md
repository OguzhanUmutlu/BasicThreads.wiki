# Sending messages

```js
const thread = Thread(() => {
  // your code here...
  // Thread.sendTo and Thread.broadcast works here too! (There's also Thread.broadcastToChannel(message) function for non-main threads, check the thread channel wiki)
})


// These will send a message to the thread we created:

thread.send("hello!")
// Or
Thread.sendTo(thread.id, "hello!")


// This will send a message to all threads:

Thread.broadcast("hello!")
```

# Handling messages

## In node.js

```js
const {parentPort} = require("worker_threads")
// Or
import {parentPort} from "worker_threads"

parentPort.on("message", message => {
  console.log("Got a message! Message: " + message)
})
```

## In web

```js
addEventListener("message", message => {
  console.log("Got a message! Message: " + message.data)
})
```