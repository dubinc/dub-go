# RejectBountySubmissionStatus

The status of the submission

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.RejectBountySubmissionStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := operations.RejectBountySubmissionStatus("custom_value")
```


## Values

| Name                                            | Value                                           |
| ----------------------------------------------- | ----------------------------------------------- |
| `RejectBountySubmissionStatusDraft`             | draft                                           |
| `RejectBountySubmissionStatusSubmitted`         | submitted                                       |
| `RejectBountySubmissionStatusApproved`          | approved                                        |
| `RejectBountySubmissionStatusRejected`          | rejected                                        |
| `RejectBountySubmissionStatusPartiallyApproved` | partiallyApproved                               |