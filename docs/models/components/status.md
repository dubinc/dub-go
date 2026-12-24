# Status

The status of the partner's enrollment in the program.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.StatusPending

// Open enum: custom values can be created with a direct type cast
custom := components.Status("custom_value")
```


## Values

| Name                | Value               |
| ------------------- | ------------------- |
| `StatusPending`     | pending             |
| `StatusApproved`    | approved            |
| `StatusRejected`    | rejected            |
| `StatusInvited`     | invited             |
| `StatusDeclined`    | declined            |
| `StatusDeactivated` | deactivated         |
| `StatusBanned`      | banned              |
| `StatusArchived`    | archived            |