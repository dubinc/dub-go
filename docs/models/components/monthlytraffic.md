# MonthlyTraffic

The partner's monthly traffic.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.MonthlyTrafficZeroToOneThousand

// Open enum: custom values can be created with a direct type cast
custom := components.MonthlyTraffic("custom_value")
```


## Values

| Name                                              | Value                                             |
| ------------------------------------------------- | ------------------------------------------------- |
| `MonthlyTrafficZeroToOneThousand`                 | ZeroToOneThousand                                 |
| `MonthlyTrafficOneThousandToTenThousand`          | OneThousandToTenThousand                          |
| `MonthlyTrafficTenThousandToFiftyThousand`        | TenThousandToFiftyThousand                        |
| `MonthlyTrafficFiftyThousandToOneHundredThousand` | FiftyThousandToOneHundredThousand                 |
| `MonthlyTrafficOneHundredThousandPlus`            | OneHundredThousandPlus                            |