# RejectionReason

Preset reason when the application was rejected.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.RejectionReasonNeedsMoreDetail

// Open enum: custom values can be created with a direct type cast
custom := components.RejectionReason("custom_value")
```


## Values

| Name                                     | Value                                    |
| ---------------------------------------- | ---------------------------------------- |
| `RejectionReasonNeedsMoreDetail`         | needsMoreDetail                          |
| `RejectionReasonDoesNotMeetRequirements` | doesNotMeetRequirements                  |
| `RejectionReasonNotTheRightFit`          | notTheRightFit                           |
| `RejectionReasonOther`                   | other                                    |