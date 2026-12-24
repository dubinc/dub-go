# ListPayoutsDefaultPayoutMethod

The partner's default payout method. Connect: Bank account payouts via Stripe Connect; Stablecoin: USDC payouts directly to a crypto wallet; PayPal: Payouts via PayPal

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ListPayoutsDefaultPayoutMethodConnect

// Open enum: custom values can be created with a direct type cast
custom := operations.ListPayoutsDefaultPayoutMethod("custom_value")
```


## Values

| Name                                       | Value                                      |
| ------------------------------------------ | ------------------------------------------ |
| `ListPayoutsDefaultPayoutMethodConnect`    | connect                                    |
| `ListPayoutsDefaultPayoutMethodStablecoin` | stablecoin                                 |
| `ListPayoutsDefaultPayoutMethodPaypal`     | paypal                                     |
| `ListPayoutsDefaultPayoutMethodTremendous` | tremendous                                 |
| `ListPayoutsDefaultPayoutMethodWire`       | wire                                       |