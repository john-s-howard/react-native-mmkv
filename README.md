# react-native-mmkv

An extremely fast key/value storage library for React Native. **~30x faster than AsyncStorage!**

MMKV is an efficient, small mobile key-value storage framework developed by WeChat. See [Tencent/MMKV](https://github.com/Tencent/MMKV) for more information.

## Features

- 🚀 **Fast**: Up to 30x faster than AsyncStorage
- 💾 **Persistent**: Data is persisted to disk, not kept in memory
- 🔐 **Encrypted**: Optional encryption support for sensitive data
- 🔑 **Type-safe**: Full TypeScript support
- 🪝 **Hooks**: Built-in React Hooks support
- 📦 **Small**: Zero dependencies, small bundle size
- 🎯 **Multi-instance**: Support for multiple storage instances
- 🌐 **Cross-platform**: Works on iOS, Android, and Web

## Installation

```bash
npm install react-native-mmkv
# or
yarn add react-native-mmkv
```

### iOS

```bash
cd ios && pod install
```

### Android

No additional setup required. The library uses autolinking.

## Quick Start

### Basic Usage

```tsx
import { MMKV } from 'react-native-mmkv';

const storage = new MMKV();

// Store values
storage.set('user.name', 'Marc');
storage.set('user.age', 21);
storage.set('is-awesome', true);

// Retrieve values
const username = storage.getString('user.name'); // 'Marc'
const age = storage.getNumber('user.age'); // 21
const isAwesome = storage.getBoolean('is-awesome'); // true

// Delete a value
storage.delete('user.name');

// Check if a key exists
if (storage.contains('user.age')) {
  console.log('User age:', storage.getNumber('user.age'));
}

// Get all keys
const keys = storage.getAllKeys(); // ['user.age', 'is-awesome']

// Clear all data
storage.clearAll();
```

### Using React Hooks

```tsx
import { useMMKVString, useMMKVNumber, useMMKVBoolean, useMMKVObject } from 'react-native-mmkv';

function App() {
  const [username, setUsername] = useMMKVString('user.name');
  const [age, setAge] = useMMKVNumber('user.age');
  const [isPremium, setIsPremium] = useMMKVBoolean('user.isPremium');
  
  const [user, setUser] = useMMKVObject<User>('user');
  
  return (
    <View>
      <Text>Welcome, {username}!</Text>
      <Button onPress={() => setUsername('John')} title="Change Name" />
    </View>
  );
}
```

## API

### MMKV Class

#### Constructor

```tsx
const storage = new MMKV(configuration?: MMKVConfiguration);
```

**Configuration Options:**

- `id` (string, default: `'mmkv.default'`): Unique identifier for the storage instance
- `path` (string, optional): Custom storage path
- `encryptionKey` (string, optional): Encryption key (max 16 bytes)

**Examples:**

```tsx
// Default instance
const storage = new MMKV();

// Custom instance ID
const userStorage = new MMKV({ id: `user-${userId}-storage` });

// Encrypted storage
const secureStorage = new MMKV({ 
  encryptionKey: 'my-encryption-key!' 
});

// Custom path
const tempStorage = new MMKV({ path: '/tmp/' });
```

#### Methods

##### `set(key: string, value: boolean | string | number | Uint8Array): void`

Store a value for the given key.

```tsx
storage.set('key', 'value');
storage.set('number', 42);
storage.set('boolean', true);
storage.set('buffer', new Uint8Array([1, 2, 3]));
```

##### `getString(key: string): string | undefined`

Get a string value.

```tsx
const value = storage.getString('key');
```

##### `getNumber(key: string): number | undefined`

Get a number value.

```tsx
const value = storage.getNumber('key');
```

##### `getBoolean(key: string): boolean | undefined`

Get a boolean value.

```tsx
const value = storage.getBoolean('key');
```

##### `getBuffer(key: string): Uint8Array | undefined`

Get a buffer value.

```tsx
const value = storage.getBuffer('key');
```

##### `contains(key: string): boolean`

Check if a key exists.

```tsx
if (storage.contains('key')) {
  // Key exists
}
```

##### `delete(key: string): void`

Delete a key.

```tsx
storage.delete('key');
```

##### `getAllKeys(): string[]`

Get all keys.

```tsx
const keys = storage.getAllKeys();
```

##### `clearAll(): void`

Delete all keys.

```tsx
storage.clearAll();
```

##### `recrypt(key: string | undefined): void`

Change the encryption key. Pass `undefined` to remove encryption.

```tsx
storage.recrypt('new-encryption-key');
storage.recrypt(undefined); // Remove encryption
```

##### `addOnValueChangedListener(onValueChanged: (key: string) => void): Listener`

Listen for value changes.

```tsx
const listener = storage.addOnValueChangedListener((key) => {
  console.log(`Value for "${key}" changed!`);
});

// Later, remove the listener
listener.remove();
```

## React Hooks

### `useMMKV()`

Get the default MMKV instance or create a custom one.

```tsx
// Default instance
const storage = useMMKV();

// Custom instance
const storage = useMMKV({ id: 'custom-storage' });
```

### `useMMKVString(key: string, instance?: MMKV): [string | undefined, (value: string | undefined) => void]`

Reactively use a string value.

```tsx
const [username, setUsername] = useMMKVString('user.name');
```

### `useMMKVNumber(key: string, instance?: MMKV): [number | undefined, (value: number | undefined) => void]`

Reactively use a number value.

```tsx
const [age, setAge] = useMMKVNumber('user.age');
```

### `useMMKVBoolean(key: string, instance?: MMKV): [boolean | undefined, (value: boolean | undefined) => void]`

Reactively use a boolean value.

```tsx
const [isPremium, setIsPremium] = useMMKVBoolean('user.isPremium');
```

### `useMMKVBuffer(key: string, instance?: MMKV): [Uint8Array | undefined, (value: Uint8Array | undefined) => void]`

Reactively use a buffer value.

```tsx
const [privateKey, setPrivateKey] = useMMKVBuffer('user.privateKey');
```

### `useMMKVObject<T>(key: string, instance?: MMKV): [T | undefined, (value: T | undefined) => void]`

Reactively use an object value (serialized as JSON).

```tsx
type User = {
  id: string;
  username: string;
  age: number;
};

const [user, setUser] = useMMKVObject<User>('user');
```

### `useMMKVListener(valueChangedListener: (key: string) => void, instance?: MMKV): void`

Listen for value changes in a component.

```tsx
useMMKVListener((key) => {
  console.log(`Value for "${key}" changed!`);
});
```

## Advanced Usage

### Multiple Instances

You can create multiple MMKV instances with different IDs:

```tsx
const globalStorage = new MMKV({ id: 'global' });
const userStorage = new MMKV({ id: `user-${userId}` });
const settingsStorage = new MMKV({ id: 'settings' });
```

### Encryption

For sensitive data, use encryption:

```tsx
const secureStorage = new MMKV({ 
  encryptionKey: 'my-encryption-key!' 
});

secureStorage.set('token', 'secret-token');
```

**Note:** Encryption keys can have a maximum length of 16 bytes.

### Storing Objects

Objects are automatically serialized/deserialized using JSON:

```tsx
const user = { id: 1, name: 'Marc', age: 21 };
storage.set('user', JSON.stringify(user)));

// Or use the object hook:
const [user, setUser] = useMMKVObject<User>('user');
```

### Migration from AsyncStorage

See the [Migration Guide](./docs/MIGRATE_FROM_ASYNC_STORAGE.md) for detailed instructions on migrating from AsyncStorage to MMKV.

## Performance

MMKV is significantly faster than AsyncStorage. Benchmarks show it's approximately **30x faster** for read/write operations.

## Requirements

- React Native >= 0.71.0
- iOS 9.0+
- Android API 21+

## Documentation

- [Hooks Documentation](./docs/HOOKS.md)
- [Listeners Documentation](./docs/LISTENERS.md)
- [Migration from AsyncStorage](./docs/MIGRATE_FROM_ASYNC_STORAGE.md)
- [State Management Wrappers](./docs/):
  - [Jotai](./docs/WRAPPER_JOTAI.md)
  - [MobX](./docs/WRAPPER_MOBX.md)
  - [MobX Persist](./docs/WRAPPER_MOBXPERSIST.md)
  - [React Query](./docs/WRAPPER_REACT_QUERY.md)
  - [Recoil](./docs/WRAPPER_RECOIL.md)
  - [Redux](./docs/WRAPPER_REDUX.md)
  - [Zustand Persist](./docs/WRAPPER_ZUSTAND_PERSIST_MIDDLEWARE.md)

## License

MIT AND BSD-3-Clause

## Author

Marc Rousavy - [@mrousavy](https://github.com/mrousavy)

## Links

- [GitHub Repository](https://github.com/mrousavy/react-native-mmkv)
- [Report an Issue](https://github.com/mrousavy/react-native-mmkv/issues)
- [MMKV (Tencent)](https://github.com/Tencent/MMKV)
