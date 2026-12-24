# ResponseBodyPaymentProcessor

The payment processor via which the sale was made.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/operations"
)

value := operations.ResponseBodyPaymentProcessorStripe

// Open enum: custom values can be created with a direct type cast
custom := operations.ResponseBodyPaymentProcessor("custom_value")
```


## Values

| Name                                       | Value                                      |
| ------------------------------------------ | ------------------------------------------ |
| `ResponseBodyPaymentProcessorStripe`       | stripe                                     |
| `ResponseBodyPaymentProcessorShopify`      | shopify                                    |
| `ResponseBodyPaymentProcessorPolar`        | polar                                      |
| `ResponseBodyPaymentProcessorPaddle`       | paddle                                     |
| `ResponseBodyPaymentProcessorApple`        | apple                                      |
| `ResponseBodyPaymentProcessorRevenuecat`   | revenuecat                                 |
| `ResponseBodyPaymentProcessorLemonsqueezy` | lemonsqueezy                               |
| `ResponseBodyPaymentProcessorDub`          | dub                                        |
| `ResponseBodyPaymentProcessorCustom`       | custom                                     |