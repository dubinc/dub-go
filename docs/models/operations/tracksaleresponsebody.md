# TrackSaleResponseBody

A sale was tracked. `customer` and `sale` can be `null` when an invoice ID or idempotency key is repeated.


## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `EventName`                                                                   | `string`                                                                      | :heavy_check_mark:                                                            | N/A                                                                           |
| `Customer`                                                                    | [*operations.TrackSaleCustomer](../../models/operations/tracksalecustomer.md) | :heavy_check_mark:                                                            | N/A                                                                           |
| `Sale`                                                                        | [*operations.TrackSaleSale](../../models/operations/tracksalesale.md)         | :heavy_check_mark:                                                            | N/A                                                                           |