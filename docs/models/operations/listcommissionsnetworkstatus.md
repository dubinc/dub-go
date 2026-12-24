# ListCommissionsNetworkStatus

The partner's network status on Dub.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListCommissionsNetworkStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := operations.ListCommissionsNetworkStatus("custom_value")
```


## Values

| Name                                    | Value                                   |
| --------------------------------------- | --------------------------------------- |
| `ListCommissionsNetworkStatusDraft`     | draft                                   |
| `ListCommissionsNetworkStatusSubmitted` | submitted                               |
| `ListCommissionsNetworkStatusApproved`  | approved                                |
| `ListCommissionsNetworkStatusRejected`  | rejected                                |
| `ListCommissionsNetworkStatusTrusted`   | trusted                                 |
| `ListCommissionsNetworkStatusBanned`    | banned                                  |