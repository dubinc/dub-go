# ListProgramApplicationsNetworkStatus

The partner's network status on Dub.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListProgramApplicationsNetworkStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := operations.ListProgramApplicationsNetworkStatus("custom_value")
```


## Values

| Name                                            | Value                                           |
| ----------------------------------------------- | ----------------------------------------------- |
| `ListProgramApplicationsNetworkStatusDraft`     | draft                                           |
| `ListProgramApplicationsNetworkStatusSubmitted` | submitted                                       |
| `ListProgramApplicationsNetworkStatusApproved`  | approved                                        |
| `ListProgramApplicationsNetworkStatusRejected`  | rejected                                        |
| `ListProgramApplicationsNetworkStatusTrusted`   | trusted                                         |
| `ListProgramApplicationsNetworkStatusBanned`    | banned                                          |