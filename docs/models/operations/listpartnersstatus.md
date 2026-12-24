# ListPartnersStatus

The status of the partner's enrollment in the program.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListPartnersStatusPending

// Open enum: custom values can be created with a direct type cast
custom := operations.ListPartnersStatus("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `ListPartnersStatusPending`     | pending                         |
| `ListPartnersStatusApproved`    | approved                        |
| `ListPartnersStatusRejected`    | rejected                        |
| `ListPartnersStatusInvited`     | invited                         |
| `ListPartnersStatusDeclined`    | declined                        |
| `ListPartnersStatusDeactivated` | deactivated                     |
| `ListPartnersStatusBanned`      | banned                          |
| `ListPartnersStatusArchived`    | archived                        |