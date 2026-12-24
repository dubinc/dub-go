# CreateMessageSourceType

Whether your program or the partner sent the message.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.CreateMessageSourceTypeProgram

// Open enum: custom values can be created with a direct type cast
custom := operations.CreateMessageSourceType("custom_value")
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `CreateMessageSourceTypeProgram` | program                          |
| `CreateMessageSourceTypePartner` | partner                          |