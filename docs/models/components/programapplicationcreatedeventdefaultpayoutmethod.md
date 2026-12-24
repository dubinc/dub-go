# ProgramApplicationCreatedEventDefaultPayoutMethod

The partner's default payout method. Connect: Bank account payouts via Stripe Connect; Stablecoin: USDC payouts directly to a crypto wallet; PayPal: Payouts via PayPal

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.ProgramApplicationCreatedEventDefaultPayoutMethodConnect

// Open enum: custom values can be created with a direct type cast
custom := components.ProgramApplicationCreatedEventDefaultPayoutMethod("custom_value")
```


## Values

| Name                                                          | Value                                                         |
| ------------------------------------------------------------- | ------------------------------------------------------------- |
| `ProgramApplicationCreatedEventDefaultPayoutMethodConnect`    | connect                                                       |
| `ProgramApplicationCreatedEventDefaultPayoutMethodStablecoin` | stablecoin                                                    |
| `ProgramApplicationCreatedEventDefaultPayoutMethodPaypal`     | paypal                                                        |
| `ProgramApplicationCreatedEventDefaultPayoutMethodTremendous` | tremendous                                                    |
| `ProgramApplicationCreatedEventDefaultPayoutMethodWire`       | wire                                                          |