# Provider

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.ProviderStripe

// Open enum: custom values can be created with a direct type cast
custom := components.Provider("custom_value")
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `ProviderStripe`  | stripe            |
| `ProviderShopify` | shopify           |
| `ProviderCustom`  | custom            |