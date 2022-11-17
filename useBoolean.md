```typescript
import { useBoolean } from "react-raw-hooks/hooks/useBoolean"
```

# Examples

## Toggle a service running
```jsx
const App = () => {
  const [running, { setTrue: on, setFalse: off }] = useBoolean(false, (run) => {
    if (run) {
      fetch('/start-service')
    } else {
      fetch('/stop-service')
    }
  })

  return (
    <div>
      <span>The Service is {running ? 'Running' : 'Stopped'}</span>
      <button onClick={on}>Start</button>
      <button onClick={off}>Stop</button>
    </div>
  )
}
```