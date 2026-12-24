# DefaultPayoutMethod

The partner's default payout method. Connect: Bank account payouts via Stripe Connect; Stablecoin: USDC payouts directly to a crypto wallet; PayPal: Payouts via PayPal

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.DefaultPayoutMethodConnect

// Open enum: custom values can be created with a direct type cast
custom := operations.DefaultPayoutMethod("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `DefaultPayoutMethodConnect`    | connect                         |
| `DefaultPayoutMethodStablecoin` | stablecoin                      |
| `DefaultPayoutMethodPaypal`     | paypal                          |
| `DefaultPayoutMethodTremendous` | tremendous                      |
| `DefaultPayoutMethodWire`       | wire                            |