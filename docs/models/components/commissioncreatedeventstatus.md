# CommissionCreatedEventStatus

The current status of the commission.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.CommissionCreatedEventStatusPending

// Open enum: custom values can be created with a direct type cast
custom := components.CommissionCreatedEventStatus("custom_value")
```


## Values

| Name                                    | Value                                   |
| --------------------------------------- | --------------------------------------- |
| `CommissionCreatedEventStatusPending`   | pending                                 |
| `CommissionCreatedEventStatusProcessed` | processed                               |
| `CommissionCreatedEventStatusPaid`      | paid                                    |
| `CommissionCreatedEventStatusRefunded`  | refunded                                |
| `CommissionCreatedEventStatusDuplicate` | duplicate                               |
| `CommissionCreatedEventStatusFraud`     | fraud                                   |
| `CommissionCreatedEventStatusCanceled`  | canceled                                |
| `CommissionCreatedEventStatusHold`      | hold                                    |