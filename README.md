# mini-emit

[![visitors][visitors-src]][visitors-href]
[![npm version][npm-version-src]][npm-version-href]
[![npm downloads][npm-downloads-src]][npm-downloads-href]
[![bundle][bundle-src]][bundle-href]
[![JSDocs][jsdocs-src]][jsdocs-href]
[![License][license-src]][license-href]

📣 **A minimal and strongly typed event emitter** with no dependencies — just ~500 bytes gzipped!

> **This library reuses and extracts parts of the core implementation from**
> [`mini-i18n`](https://www.npmjs.com/package/mini-i18n).
> The original logic was refined and optimized for a standalone event emitter.

## ✨ Features

- ✅ Type-safe event definitions
- 📦 Zero dependencies and ultra-lightweight
- 🧠 Simple API: `on`, `off`, `once`, `emit`, `clear`
- 🧩 Can be used in both browser and Node.js environments
- ⚙️ Ideal for internal module-level event handling

## 📦 Installation

Using npm:

```bash
npm install mini-emit
````

Using CDN:

```html
<script src="https://cdn.jsdelivr.net/npm/mini-emit"></script>
<!-- or -->
<script src="https://unpkg.com/mini-emit"></script>

<script>
  const emitter = new miniemit.EventEmitter()
</script>
```

## 🚀 Usage Example

```ts
import { EventEmitter } from 'mini-emit'

interface Events {
  ready: void
  message: string
  data: { id: number, name: string }
}

const emitter = new EventEmitter<Events>()

// Subscribe to events
const stop = emitter.on('message', (msg) => {
  console.log('Got message:', msg)
})

// Emit events
emitter.emit('ready')
emitter.emit('message', 'Hello world')
emitter.emit('data', { id: 1, name: 'Lete' })

// One-time listener
emitter.once('ready', () => {
  console.log('Only once!')
})

// Remove listener
stop()

// Clear all listeners
emitter.clear()

// Clear specific event listeners
emitter.clear('message')
```

## 🧩 API

### `new EventEmitter<T>()`

Create a new event emitter instance with optional event type map.

### `on(event, listener): () => void`

Add a listener to the specified event.

```ts
const off = emitter.on('eventName', (payload) => {})
off() // Cancel the listener
```

### `once(event, listener): () => void`

Listen to an event only once.

```ts
emitter.once('eventName', (payload) => {
  console.log('Triggered only once')
})
```

### `off(event, listener): void`

Remove a specific listener.

```ts
emitter.off('eventName', listener)
```

### `emit(event, payload?): void`

Emit an event with optional payload.

```ts
emitter.emit('eventName', data)
```

### `clear(event?): void`

Clear all listeners or only listeners for a specific event.

```ts
emitter.clear() // Clear all
emitter.clear('eventName') // Clear specific
```

## 🔧 Type Safety

With TypeScript, you can provide an `EventMap` type to get full type checking on event names and payloads.

```ts
interface EventMap {
  login: { userId: string }
  logout: void
}

const emitter = new EventEmitter<EventMap>()

emitter.emit('login', { userId: 'abc123' }) // ✅ OK
emitter.emit('logout') // ✅ OK
emitter.emit('logout', 'unexpected') // ❌ Type error
```

## 📄 License

[MIT](./LICENSE) License © [Lete114](https://github.com/lete114)

<!-- Badges -->

[visitors-src]: https://visitor-badge.imlete.cn/?id=github.CreateWheel.mini-emit&labelColor=080f12&color=1fa669&type=pv&style=flat
[visitors-href]: https://github.com/Lete114/visitor-badge
[npm-version-src]: https://img.shields.io/npm/v/mini-emit?style=flat&colorA=080f12&colorB=1fa669
[npm-version-href]: https://npmjs.com/package/mini-emit
[npm-downloads-src]: https://img.shields.io/npm/dm/mini-emit?style=flat&colorA=080f12&colorB=1fa669
[npm-downloads-href]: https://npmjs.com/package/mini-emit
[bundle-src]: https://img.shields.io/bundlephobia/minzip/mini-emit?style=flat&colorA=080f12&colorB=1fa669&label=minzip
[bundle-href]: https://bundlephobia.com/result?p=mini-emit
[license-src]: https://img.shields.io/github/license/CreateWheel/mini-emit.svg?style=flat&colorA=080f12&colorB=1fa669
[license-href]: https://github.com/CreateWheel/mini-emit/blob/main/LICENSE
[jsdocs-src]: https://img.shields.io/badge/jsdocs-reference-080f12?style=flat&colorA=080f12&colorB=1fa669
[jsdocs-href]: https://www.jsdocs.io/package/mini-emit
