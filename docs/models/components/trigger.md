# Trigger

The type of trigger method: link click, QR scan, page view, deep link or direct attribution

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.TriggerQr

// Open enum: custom values can be created with a direct type cast
custom := components.Trigger("custom_value")
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `TriggerQr`       | qr                |
| `TriggerLink`     | link              |
| `TriggerPageview` | pageview          |
| `TriggerDeeplink` | deeplink          |
| `TriggerDirect`   | direct            |