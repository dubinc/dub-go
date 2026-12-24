# CreatePartnerBannedReason

If the partner was banned from the program, this is the reason for the ban.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.CreatePartnerBannedReasonTosViolation

// Open enum: custom values can be created with a direct type cast
custom := operations.CreatePartnerBannedReason("custom_value")
```


## Values

| Name                                            | Value                                           |
| ----------------------------------------------- | ----------------------------------------------- |
| `CreatePartnerBannedReasonTosViolation`         | tos_violation                                   |
| `CreatePartnerBannedReasonInappropriateContent` | inappropriate_content                           |
| `CreatePartnerBannedReasonFakeTraffic`          | fake_traffic                                    |
| `CreatePartnerBannedReasonFraud`                | fraud                                           |
| `CreatePartnerBannedReasonSpam`                 | spam                                            |
| `CreatePartnerBannedReasonBrandAbuse`           | brand_abuse                                     |