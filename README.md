# redux-dynamic

[![npm version](https://img.shields.io/npm/v/redux-dynamic.svg?style=flat-square)](https://www.npmjs.com/package/redux-dynamic)
[![npm downloads](https://img.shields.io/npm/dm/redux-dynamic.svg?style=flat-square)](https://www.npmjs.com/package/redux-dynamic)

Allow add or remove redux modules dynamically (for example: on route change).

```
npm install --save redux-dynamic
```

## Usage

```js
import { createInstance } from 'redux-dynamic'

const counterReducer = (state = { count: 0 }, action) => {
  if (action.type === 'INCREMENT') {
    return { ...state, count: state.count + 1 }
  }
  return state
}

const dynamicStore = createInstance({
  key: 'counter',
  initial: { count: 0 },
  reducer: counterReducer,
})
const store = dynamicStore.getStore()

store.dispatch({ type: 'INCREMENT' })
console.log(store.getState()) // { counter: { count: 1 } }

// Add another module to the store at runtime.
dynamicStore.attach({
  key: 'todos',
  initial: { items: [] },
  reducer: (state = { items: [] }) => state,
})
console.log(store.getState()) // { counter: { count: 1 }, todos: { items: [] } }

// Remove the module and its state when it is no longer needed.
dynamicStore.detach({ key: 'todos' })
console.log(store.getState()) // { counter: { count: 1 } }
```

## Example

[base example](https://github.com/pofigizm/redux-dynamic/tree/master/example)

[only diff to base react app](https://github.com/pofigizm/redux-dynamic/commit/e517ff64a05aad8a118f0ca5e04d4df2b2c8890c)
