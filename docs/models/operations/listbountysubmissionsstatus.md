# ListBountySubmissionsStatus

The status of the submission

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListBountySubmissionsStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := operations.ListBountySubmissionsStatus("custom_value")
```


## Values

| Name                                           | Value                                          |
| ---------------------------------------------- | ---------------------------------------------- |
| `ListBountySubmissionsStatusDraft`             | draft                                          |
| `ListBountySubmissionsStatusSubmitted`         | submitted                                      |
| `ListBountySubmissionsStatusApproved`          | approved                                       |
| `ListBountySubmissionsStatusRejected`          | rejected                                       |
| `ListBountySubmissionsStatusPartiallyApproved` | partiallyApproved                              |