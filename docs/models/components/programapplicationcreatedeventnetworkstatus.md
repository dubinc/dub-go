# ProgramApplicationCreatedEventNetworkStatus

The partner's network status on Dub.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.ProgramApplicationCreatedEventNetworkStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := components.ProgramApplicationCreatedEventNetworkStatus("custom_value")
```


## Values

| Name                                                   | Value                                                  |
| ------------------------------------------------------ | ------------------------------------------------------ |
| `ProgramApplicationCreatedEventNetworkStatusDraft`     | draft                                                  |
| `ProgramApplicationCreatedEventNetworkStatusSubmitted` | submitted                                              |
| `ProgramApplicationCreatedEventNetworkStatusApproved`  | approved                                               |
| `ProgramApplicationCreatedEventNetworkStatusRejected`  | rejected                                               |
| `ProgramApplicationCreatedEventNetworkStatusTrusted`   | trusted                                                |
| `ProgramApplicationCreatedEventNetworkStatusBanned`    | banned                                                 |