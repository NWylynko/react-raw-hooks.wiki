```typescript
import { useCount } from "react-raw-hooks/hooks/useCount"
```

# Examples

## Simple Counter
```typescript
const App = () => {
  const [count, { increment, decrement }] = useCount()

  return (
    <>
      <span>Count: {count}</span>
      <button onClick={increment}>Increment</button>
      <button onClick={decrement}>Decrement</button>
    </>
  ) 
}
```

## Custom Step Counter
```typescript
const App = () => {
  const [count, { increment, decrement, reset }] = useCount(50, { step: 5 })

  return (
    <>
      <span>Count: {count}</span>
      <button onClick={increment}>Increment</button>
      <button onClick={decrement}>Decrement</button>
      <button onClick={reset}>Reset Count</button>
    </>
  ) 
}
```

## Add and Subtract Counter
```typescript
const App = () => {
  const [count, { add, subtract }] = useCount(50)

  return (
    <>
      <span>Count: {count}</span>
      <button onClick={() => add(10)}>Add 10</button>
      <button onClick={() => subtract(15)}>Minus 15</button>
    </>
  ) 
}
```

## Set a max and min Value
```typescript
const App = () => {
  const [count, { increment, decrement }] = useCount(50, { max: 100, min: 0, step: 5 })

  return (
    <>
      <span>Count: {count}</span>
      <button onClick={increment}>[+]</button>
      <button onClick={decrement}>[-]</button>
    </>
  ) 
}
```