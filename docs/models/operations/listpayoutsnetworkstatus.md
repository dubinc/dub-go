# ListPayoutsNetworkStatus

The partner's network status on Dub.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListPayoutsNetworkStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := operations.ListPayoutsNetworkStatus("custom_value")
```


## Values

| Name                                | Value                               |
| ----------------------------------- | ----------------------------------- |
| `ListPayoutsNetworkStatusDraft`     | draft                               |
| `ListPayoutsNetworkStatusSubmitted` | submitted                           |
| `ListPayoutsNetworkStatusApproved`  | approved                            |
| `ListPayoutsNetworkStatusRejected`  | rejected                            |
| `ListPayoutsNetworkStatusTrusted`   | trusted                             |
| `ListPayoutsNetworkStatusBanned`    | banned                              |