# CreatePartnerStatus

The status of the partner's enrollment in the program.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.CreatePartnerStatusPending

// Open enum: custom values can be created with a direct type cast
custom := operations.CreatePartnerStatus("custom_value")
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `CreatePartnerStatusPending`     | pending                          |
| `CreatePartnerStatusApproved`    | approved                         |
| `CreatePartnerStatusRejected`    | rejected                         |
| `CreatePartnerStatusInvited`     | invited                          |
| `CreatePartnerStatusDeclined`    | declined                         |
| `CreatePartnerStatusDeactivated` | deactivated                      |
| `CreatePartnerStatusBanned`      | banned                           |
| `CreatePartnerStatusArchived`    | archived                         |