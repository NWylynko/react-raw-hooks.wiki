```typescript
import { useInput } from "react-raw-hooks/hooks/useInput"
```

# Examples

## Simple pass through to input
```jsx
const App = () => {
  const input = useInput()

  const handleClick = () => {
    console.log(input.value)
  }

  return (
    <>
      <input {...input} />
      <button onClick={handleClick}>Continue</button>
    </>
  )
}
```

## Multiple inputs
```jsx
const App = () => {
  const name = useInput()
  const email = useInput()

  const handleClick = () => {
    console.log(name.value, email.value)
  }

  return (
    <>
      <input {...name} />
      <input {...email} />
      <button onClick={handleClick}>Continue</button>
    </>
  )
}
```