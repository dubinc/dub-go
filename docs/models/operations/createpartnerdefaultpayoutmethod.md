# CreatePartnerDefaultPayoutMethod

The partner's default payout method. Connect: Bank account payouts via Stripe Connect; Stablecoin: USDC payouts directly to a crypto wallet; PayPal: Payouts via PayPal

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.CreatePartnerDefaultPayoutMethodConnect

// Open enum: custom values can be created with a direct type cast
custom := operations.CreatePartnerDefaultPayoutMethod("custom_value")
```


## Values

| Name                                         | Value                                        |
| -------------------------------------------- | -------------------------------------------- |
| `CreatePartnerDefaultPayoutMethodConnect`    | connect                                      |
| `CreatePartnerDefaultPayoutMethodStablecoin` | stablecoin                                   |
| `CreatePartnerDefaultPayoutMethodPaypal`     | paypal                                       |
| `CreatePartnerDefaultPayoutMethodTremendous` | tremendous                                   |
| `CreatePartnerDefaultPayoutMethodWire`       | wire                                         |