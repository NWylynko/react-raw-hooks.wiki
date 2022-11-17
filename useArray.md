```typescript
import { useArray } from "react-raw-hooks/hooks/useArray"
```

# Examples

## Push to an array
```jsx
const App = () => {
  const [items, fns] = useArray([5, 6, 7, 8])

  return (
    <div>
      {items.map(n => <span>{n}, </span>)}
      <button onClick={() => fns.push(10)}></button>
    </div>
  )
}
```