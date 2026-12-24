# ListMessagesSourceType

Whether your program or the partner sent the message.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListMessagesSourceTypeProgram

// Open enum: custom values can be created with a direct type cast
custom := operations.ListMessagesSourceType("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `ListMessagesSourceTypeProgram` | program                         |
| `ListMessagesSourceTypePartner` | partner                         |