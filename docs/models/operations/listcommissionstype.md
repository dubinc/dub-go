# ListCommissionsType

The type of commission. Can be `click`, `lead`, `sale`, `referral`, or `custom`.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListCommissionsTypeClick

// Open enum: custom values can be created with a direct type cast
custom := operations.ListCommissionsType("custom_value")
```


## Values

| Name                          | Value                         |
| ----------------------------- | ----------------------------- |
| `ListCommissionsTypeClick`    | click                         |
| `ListCommissionsTypeLead`     | lead                          |
| `ListCommissionsTypeSale`     | sale                          |
| `ListCommissionsTypeReferral` | referral                      |
| `ListCommissionsTypeCustom`   | custom                        |