- [Node.js](#nodejs)
- [Web](#web)

## Node.js

First run:

```bash
npm install basicthreads
```

```js
const Thread = require("basicthreads");
// OR
import Thread from "basicthreads";


const thread = Thread(() => 2 + 2);
```

## Web

```html

<script src="https://unpkg.com/basicthreads"></script>
<script>
    const thread = Thread(() => 2 + 2);
</script>

<!-- OR -->

<script type="module">
    import Thread from "https://unpkg.com/basicthreads/index.module.min.js";

    const thread = Thread(() => 2 + 2);
</script>
```

# [Next: Using threads](./Using-threads)