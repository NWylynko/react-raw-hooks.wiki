```typescript
import { useMap } from "react-raw-hooks/hooks/useMap"
```

# Examples

## Create an Inventory
```typescript

type Item = "wood" | "brick" | "store"
type Quantity = number

const initialInventory = new Map<Item, Quantity>([
  ["wood", 50],
  ["brick", 25],
  ["store", 75],
])

const App = () => {
  const inventory = useMap(initialInventory)

  return (
    <>
      <span>You have {inventory.get("wood")} Wood</span>
      <span>You have {inventory.get("brick")} Bricks</span>
    </>
  )
}
```