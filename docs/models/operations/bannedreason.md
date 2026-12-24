# BannedReason

If the partner was banned from the program, this is the reason for the ban.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.BannedReasonTosViolation

// Open enum: custom values can be created with a direct type cast
custom := operations.BannedReason("custom_value")
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `BannedReasonTosViolation`         | tos_violation                      |
| `BannedReasonInappropriateContent` | inappropriate_content              |
| `BannedReasonFakeTraffic`          | fake_traffic                       |
| `BannedReasonFraud`                | fraud                              |
| `BannedReasonSpam`                 | spam                               |
| `BannedReasonBrandAbuse`           | brand_abuse                        |