# UpdateCommissionStatus

The current status of the commission.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.UpdateCommissionStatusPending

// Open enum: custom values can be created with a direct type cast
custom := operations.UpdateCommissionStatus("custom_value")
```


## Values

| Name                              | Value                             |
| --------------------------------- | --------------------------------- |
| `UpdateCommissionStatusPending`   | pending                           |
| `UpdateCommissionStatusProcessed` | processed                         |
| `UpdateCommissionStatusPaid`      | paid                              |
| `UpdateCommissionStatusRefunded`  | refunded                          |
| `UpdateCommissionStatusDuplicate` | duplicate                         |
| `UpdateCommissionStatusFraud`     | fraud                             |
| `UpdateCommissionStatusCanceled`  | canceled                          |
| `UpdateCommissionStatusHold`      | hold                              |