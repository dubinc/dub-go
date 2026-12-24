# IdentityVerificationStatus

The partner's identity verification status. Null means not yet initiated.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.IdentityVerificationStatusStarted

// Open enum: custom values can be created with a direct type cast
custom := components.IdentityVerificationStatus("custom_value")
```


## Values

| Name                                              | Value                                             |
| ------------------------------------------------- | ------------------------------------------------- |
| `IdentityVerificationStatusStarted`               | started                                           |
| `IdentityVerificationStatusSubmitted`             | submitted                                         |
| `IdentityVerificationStatusApproved`              | approved                                          |
| `IdentityVerificationStatusDeclined`              | declined                                          |
| `IdentityVerificationStatusResubmissionRequested` | resubmissionRequested                             |
| `IdentityVerificationStatusExpired`               | expired                                           |
| `IdentityVerificationStatusAbandoned`             | abandoned                                         |
| `IdentityVerificationStatusReview`                | review                                            |