# UpdateCommissionType

The type of commission. Can be `click`, `lead`, `sale`, `referral`, or `custom`.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.UpdateCommissionTypeClick

// Open enum: custom values can be created with a direct type cast
custom := operations.UpdateCommissionType("custom_value")
```


## Values

| Name                           | Value                          |
| ------------------------------ | ------------------------------ |
| `UpdateCommissionTypeClick`    | click                          |
| `UpdateCommissionTypeLead`     | lead                           |
| `UpdateCommissionTypeSale`     | sale                           |
| `UpdateCommissionTypeReferral` | referral                       |
| `UpdateCommissionTypeCustom`   | custom                         |