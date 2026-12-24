# SourceType

Whether your program or the partner sent the message.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.SourceTypeProgram

// Open enum: custom values can be created with a direct type cast
custom := components.SourceType("custom_value")
```


## Values

| Name                | Value               |
| ------------------- | ------------------- |
| `SourceTypeProgram` | program             |
| `SourceTypePartner` | partner             |