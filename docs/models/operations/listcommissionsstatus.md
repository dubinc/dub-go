# ListCommissionsStatus

The current status of the commission.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListCommissionsStatusPending

// Open enum: custom values can be created with a direct type cast
custom := operations.ListCommissionsStatus("custom_value")
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `ListCommissionsStatusPending`   | pending                          |
| `ListCommissionsStatusProcessed` | processed                        |
| `ListCommissionsStatusPaid`      | paid                             |
| `ListCommissionsStatusRefunded`  | refunded                         |
| `ListCommissionsStatusDuplicate` | duplicate                        |
| `ListCommissionsStatusFraud`     | fraud                            |
| `ListCommissionsStatusCanceled`  | canceled                         |
| `ListCommissionsStatusHold`      | hold                             |