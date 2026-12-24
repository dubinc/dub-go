# ApproveBountySubmissionStatus

The status of the submission

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ApproveBountySubmissionStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := operations.ApproveBountySubmissionStatus("custom_value")
```


## Values

| Name                                             | Value                                            |
| ------------------------------------------------ | ------------------------------------------------ |
| `ApproveBountySubmissionStatusDraft`             | draft                                            |
| `ApproveBountySubmissionStatusSubmitted`         | submitted                                        |
| `ApproveBountySubmissionStatusApproved`          | approved                                         |
| `ApproveBountySubmissionStatusRejected`          | rejected                                         |
| `ApproveBountySubmissionStatusPartiallyApproved` | partiallyApproved                                |