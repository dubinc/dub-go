# BulkUpdateCommissionsCommissionsStatus

The current status of the commission.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.BulkUpdateCommissionsCommissionsStatusPending

// Open enum: custom values can be created with a direct type cast
custom := operations.BulkUpdateCommissionsCommissionsStatus("custom_value")
```


## Values

| Name                                              | Value                                             |
| ------------------------------------------------- | ------------------------------------------------- |
| `BulkUpdateCommissionsCommissionsStatusPending`   | pending                                           |
| `BulkUpdateCommissionsCommissionsStatusProcessed` | processed                                         |
| `BulkUpdateCommissionsCommissionsStatusPaid`      | paid                                              |
| `BulkUpdateCommissionsCommissionsStatusRefunded`  | refunded                                          |
| `BulkUpdateCommissionsCommissionsStatusDuplicate` | duplicate                                         |
| `BulkUpdateCommissionsCommissionsStatusFraud`     | fraud                                             |
| `BulkUpdateCommissionsCommissionsStatusCanceled`  | canceled                                          |
| `BulkUpdateCommissionsCommissionsStatusHold`      | hold                                              |