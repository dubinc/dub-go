# ProgramApplicationCreatedEventStatus

The status of the partner's enrollment in the program.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.ProgramApplicationCreatedEventStatusPending

// Open enum: custom values can be created with a direct type cast
custom := components.ProgramApplicationCreatedEventStatus("custom_value")
```


## Values

| Name                                              | Value                                             |
| ------------------------------------------------- | ------------------------------------------------- |
| `ProgramApplicationCreatedEventStatusPending`     | pending                                           |
| `ProgramApplicationCreatedEventStatusApproved`    | approved                                          |
| `ProgramApplicationCreatedEventStatusRejected`    | rejected                                          |
| `ProgramApplicationCreatedEventStatusInvited`     | invited                                           |
| `ProgramApplicationCreatedEventStatusDeclined`    | declined                                          |
| `ProgramApplicationCreatedEventStatusDeactivated` | deactivated                                       |
| `ProgramApplicationCreatedEventStatusBanned`      | banned                                            |
| `ProgramApplicationCreatedEventStatusArchived`    | archived                                          |