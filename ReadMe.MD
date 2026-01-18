module/retry - V8 module

This module is a tiny placeholder that demonstrates how to wire up a V8 module
entrypoint and return a consistent response object. It is intended as a starting
point for building retry helpers in workflows.

Learn more at https://instago.ai.

Technical reference

Exports
- example(args)
  - Returns: { ok, args }

Usage
```js
const retry = require('retry@latest');

const res = retry.example({ foo: 'bar' });
// res => { ok: true, args: { foo: 'bar' } }
```

Configuration
- No environment keys are required or optional.

Examples
```js
const retry = require('retry@latest');

function run() {
  const out = retry.example({ task: 'demo' });
  if (!out.ok) {
    console.error('retry example failed');
  } else {
    console.log('retry example ok:', out.args);
  }
}

run();
```
