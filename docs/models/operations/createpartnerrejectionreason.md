# CreatePartnerRejectionReason

Preset reason when the application was rejected.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.CreatePartnerRejectionReasonNeedsMoreDetail

// Open enum: custom values can be created with a direct type cast
custom := operations.CreatePartnerRejectionReason("custom_value")
```


## Values

| Name                                                  | Value                                                 |
| ----------------------------------------------------- | ----------------------------------------------------- |
| `CreatePartnerRejectionReasonNeedsMoreDetail`         | needsMoreDetail                                       |
| `CreatePartnerRejectionReasonDoesNotMeetRequirements` | doesNotMeetRequirements                               |
| `CreatePartnerRejectionReasonNotTheRightFit`          | notTheRightFit                                        |
| `CreatePartnerRejectionReasonOther`                   | other                                                 |