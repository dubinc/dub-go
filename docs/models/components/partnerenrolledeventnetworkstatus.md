# PartnerEnrolledEventNetworkStatus

The partner's network status on Dub.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.PartnerEnrolledEventNetworkStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := components.PartnerEnrolledEventNetworkStatus("custom_value")
```


## Values

| Name                                         | Value                                        |
| -------------------------------------------- | -------------------------------------------- |
| `PartnerEnrolledEventNetworkStatusDraft`     | draft                                        |
| `PartnerEnrolledEventNetworkStatusSubmitted` | submitted                                    |
| `PartnerEnrolledEventNetworkStatusApproved`  | approved                                     |
| `PartnerEnrolledEventNetworkStatusRejected`  | rejected                                     |
| `PartnerEnrolledEventNetworkStatusTrusted`   | trusted                                      |
| `PartnerEnrolledEventNetworkStatusBanned`    | banned                                       |