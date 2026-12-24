# CreatePartnerNetworkStatus

The partner's network status on Dub.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.CreatePartnerNetworkStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := operations.CreatePartnerNetworkStatus("custom_value")
```


## Values

| Name                                  | Value                                 |
| ------------------------------------- | ------------------------------------- |
| `CreatePartnerNetworkStatusDraft`     | draft                                 |
| `CreatePartnerNetworkStatusSubmitted` | submitted                             |
| `CreatePartnerNetworkStatusApproved`  | approved                              |
| `CreatePartnerNetworkStatusRejected`  | rejected                              |
| `CreatePartnerNetworkStatusTrusted`   | trusted                               |
| `CreatePartnerNetworkStatusBanned`    | banned                                |