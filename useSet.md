```typescript
import { useSet } from "react-raw-hooks/hooks/useSet"
```

# Examples

## Store a grocery list
```jsx

const initialGroceries = new Set(["potatos", "beans", "ice-cream"])

const App = () => {
  const input = useInput()
  const groceries = useSet(initialGroceries)

  const handleClick = () => {
    groceries.add(input.value)
  }

  return (
    <>
      <label>Add an item to the grocery list</label>
      <input {...input} />
      <button onClick={handleClick}>Add</button>
    </>
  )
}
```