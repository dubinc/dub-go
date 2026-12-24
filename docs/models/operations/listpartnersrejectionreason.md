# ListPartnersRejectionReason

Preset reason when the application was rejected.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListPartnersRejectionReasonNeedsMoreDetail

// Open enum: custom values can be created with a direct type cast
custom := operations.ListPartnersRejectionReason("custom_value")
```


## Values

| Name                                                 | Value                                                |
| ---------------------------------------------------- | ---------------------------------------------------- |
| `ListPartnersRejectionReasonNeedsMoreDetail`         | needsMoreDetail                                      |
| `ListPartnersRejectionReasonDoesNotMeetRequirements` | doesNotMeetRequirements                              |
| `ListPartnersRejectionReasonNotTheRightFit`          | notTheRightFit                                       |
| `ListPartnersRejectionReasonOther`                   | other                                                |