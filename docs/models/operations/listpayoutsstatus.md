# ListPayoutsStatus

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListPayoutsStatusPending

// Open enum: custom values can be created with a direct type cast
custom := operations.ListPayoutsStatus("custom_value")
```


## Values

| Name                          | Value                         |
| ----------------------------- | ----------------------------- |
| `ListPayoutsStatusPending`    | pending                       |
| `ListPayoutsStatusProcessing` | processing                    |
| `ListPayoutsStatusProcessed`  | processed                     |
| `ListPayoutsStatusSent`       | sent                          |
| `ListPayoutsStatusCompleted`  | completed                     |
| `ListPayoutsStatusFailed`     | failed                        |
| `ListPayoutsStatusCanceled`   | canceled                      |