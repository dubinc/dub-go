# Code

The error code.

## Example Usage

```go
import (
	"github.com/dubinc/dub-go/models/components"
)

value := components.CodeBadRequest

// Open enum: custom values can be created with a direct type cast
custom := components.Code("custom_value")
```


## Values

| Name                      | Value                     |
| ------------------------- | ------------------------- |
| `CodeBadRequest`          | bad_request               |
| `CodeUnauthorized`        | unauthorized              |
| `CodeForbidden`           | forbidden                 |
| `CodeExceededLimit`       | exceeded_limit            |
| `CodeNotFound`            | not_found                 |
| `CodeConflict`            | conflict                  |
| `CodeInvitePending`       | invite_pending            |
| `CodeInviteExpired`       | invite_expired            |
| `CodeUnprocessableEntity` | unprocessable_entity      |
| `CodeRateLimitExceeded`   | rate_limit_exceeded       |
| `CodeInternalServerError` | internal_server_error     |
| `CodeServiceUnavailable`  | service_unavailable       |