# CommissionCreatedEventType

The type of commission. Can be `click`, `lead`, `sale`, `referral`, or `custom`.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.CommissionCreatedEventTypeClick

// Open enum: custom values can be created with a direct type cast
custom := components.CommissionCreatedEventType("custom_value")
```


## Values

| Name                                 | Value                                |
| ------------------------------------ | ------------------------------------ |
| `CommissionCreatedEventTypeClick`    | click                                |
| `CommissionCreatedEventTypeLead`     | lead                                 |
| `CommissionCreatedEventTypeSale`     | sale                                 |
| `CommissionCreatedEventTypeReferral` | referral                             |
| `CommissionCreatedEventTypeCustom`   | custom                               |