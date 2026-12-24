# ProgramApplicationSubmittedEventStatus

The status of the partner's enrollment in the program.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.ProgramApplicationSubmittedEventStatusPending

// Open enum: custom values can be created with a direct type cast
custom := components.ProgramApplicationSubmittedEventStatus("custom_value")
```


## Values

| Name                                                | Value                                               |
| --------------------------------------------------- | --------------------------------------------------- |
| `ProgramApplicationSubmittedEventStatusPending`     | pending                                             |
| `ProgramApplicationSubmittedEventStatusApproved`    | approved                                            |
| `ProgramApplicationSubmittedEventStatusRejected`    | rejected                                            |
| `ProgramApplicationSubmittedEventStatusInvited`     | invited                                             |
| `ProgramApplicationSubmittedEventStatusDeclined`    | declined                                            |
| `ProgramApplicationSubmittedEventStatusDeactivated` | deactivated                                         |
| `ProgramApplicationSubmittedEventStatusBanned`      | banned                                              |
| `ProgramApplicationSubmittedEventStatusArchived`    | archived                                            |