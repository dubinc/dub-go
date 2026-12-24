# Analytics

## Overview

### Available Operations

* [Retrieve](#retrieve) - Retrieve analytics

## Retrieve

Retrieve clicks, leads and sales for the authenticated workspace, as a total, a timeseries or broken down by a dimension such as country or link. Narrow the results with filters such as `linkId`, `domain`, `tagId`, `folderId`, `partnerId` or `customerId`. The response shape depends on the `event` and `groupBy` query parameters.

### Example Usage

<!-- UsageSnippet language="go" operationID="retrieveAnalytics" method="get" path="/analytics" -->
```go
package main

import(
	"context"
	dubgo "github.com/dubinc/dub-go"
	"github.com/dubinc/dub-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := dubgo.New(
        dubgo.WithSecurity("DUB_API_KEY"),
    )

    res, err := s.Analytics.Retrieve(ctx, operations.RetrieveAnalyticsRequest{
        Event: operations.EventLeads.ToPointer(),
        Domain: dubgo.Pointer("dub.co"),
        Timezone: dubgo.Pointer("America/New_York"),
        City: dubgo.Pointer("New York"),
        Device: dubgo.Pointer("Desktop"),
        Browser: dubgo.Pointer("Chrome"),
        Os: dubgo.Pointer("Windows"),
        Referer: dubgo.Pointer("google.com"),
        RefererURL: dubgo.Pointer("https://dub.co/blog"),
        Query: dubgo.Pointer("metadata['key']:'value'"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        switch res.Type {
            case operations.RetrieveAnalyticsResponseBodyTypeAnalyticsCount:
                // res.AnalyticsCount is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsTimeseries:
                // res.ArrayOfAnalyticsTimeseries is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsContinents:
                // res.ArrayOfAnalyticsContinents is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsCountries:
                // res.ArrayOfAnalyticsCountries is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsRegions:
                // res.ArrayOfAnalyticsRegions is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsCities:
                // res.ArrayOfAnalyticsCities is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsDevices:
                // res.ArrayOfAnalyticsDevices is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsBrowsers:
                // res.ArrayOfAnalyticsBrowsers is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsOS:
                // res.ArrayOfAnalyticsOS is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsTriggers:
                // res.ArrayOfAnalyticsTriggers is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsEventNames:
                // res.ArrayOfAnalyticsEventNames is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsReferers:
                // res.ArrayOfAnalyticsReferers is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsRefererUrls:
                // res.ArrayOfAnalyticsRefererUrls is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsTopLinks:
                // res.ArrayOfAnalyticsTopLinks is populated
            case operations.RetrieveAnalyticsResponseBodyTypeArrayOfAnalyticsTopUrls:
                // res.ArrayOfAnalyticsTopUrls is populated
        }

    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [operations.RetrieveAnalyticsRequest](../../models/operations/retrieveanalyticsrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][operations.Option](../../models/operations/option.md)                                   | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*operations.RetrieveAnalyticsResponseBody](../../models/operations/retrieveanalyticsresponsebody.md), error**

### Errors

| Error Type                    | Status Code                   | Content Type                  |
| ----------------------------- | ----------------------------- | ----------------------------- |
| sdkerrors.BadRequest          | 400                           | application/json              |
| sdkerrors.Unauthorized        | 401                           | application/json              |
| sdkerrors.Forbidden           | 403                           | application/json              |
| sdkerrors.NotFound            | 404                           | application/json              |
| sdkerrors.Conflict            | 409                           | application/json              |
| sdkerrors.InviteExpired       | 410                           | application/json              |
| sdkerrors.UnprocessableEntity | 422                           | application/json              |
| sdkerrors.RateLimitExceeded   | 429                           | application/json              |
| sdkerrors.InternalServerError | 500                           | application/json              |
| sdkerrors.SDKError            | 4XX, 5XX                      | \*/\*                         |