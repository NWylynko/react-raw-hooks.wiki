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