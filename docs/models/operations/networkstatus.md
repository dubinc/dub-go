# NetworkStatus

The partner's network status on Dub.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.NetworkStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := operations.NetworkStatus("custom_value")
```


## Values

| Name                     | Value                    |
| ------------------------ | ------------------------ |
| `NetworkStatusDraft`     | draft                    |
| `NetworkStatusSubmitted` | submitted                |
| `NetworkStatusApproved`  | approved                 |
| `NetworkStatusRejected`  | rejected                 |
| `NetworkStatusTrusted`   | trusted                  |
| `NetworkStatusBanned`    | banned                   |