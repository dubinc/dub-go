# UpdateCommissionNetworkStatus

The partner's network status on Dub.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.UpdateCommissionNetworkStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := operations.UpdateCommissionNetworkStatus("custom_value")
```


## Values

| Name                                     | Value                                    |
| ---------------------------------------- | ---------------------------------------- |
| `UpdateCommissionNetworkStatusDraft`     | draft                                    |
| `UpdateCommissionNetworkStatusSubmitted` | submitted                                |
| `UpdateCommissionNetworkStatusApproved`  | approved                                 |
| `UpdateCommissionNetworkStatusRejected`  | rejected                                 |
| `UpdateCommissionNetworkStatusTrusted`   | trusted                                  |
| `UpdateCommissionNetworkStatusBanned`    | banned                                   |