# ListProgramApplicationsStatus

The status of the partner's enrollment in the program.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListProgramApplicationsStatusPending

// Open enum: custom values can be created with a direct type cast
custom := operations.ListProgramApplicationsStatus("custom_value")
```


## Values

| Name                                       | Value                                      |
| ------------------------------------------ | ------------------------------------------ |
| `ListProgramApplicationsStatusPending`     | pending                                    |
| `ListProgramApplicationsStatusApproved`    | approved                                   |
| `ListProgramApplicationsStatusRejected`    | rejected                                   |
| `ListProgramApplicationsStatusInvited`     | invited                                    |
| `ListProgramApplicationsStatusDeclined`    | declined                                   |
| `ListProgramApplicationsStatusDeactivated` | deactivated                                |
| `ListProgramApplicationsStatusBanned`      | banned                                     |
| `ListProgramApplicationsStatusArchived`    | archived                                   |