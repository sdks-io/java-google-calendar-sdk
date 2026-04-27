# Free Busy

Query free/busy information for calendars and groups.

```java
FreeBusyApi freeBusyApi = client.getFreeBusyApi();
```

## Class Name

`FreeBusyApi`


# Query Free Busy

Returns free/busy information for a set of calendars and groups.

```java
CompletableFuture<ApiResponse<FreeBusyResponse>> queryFreeBusyAsync(
    final FreeBusyRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`FreeBusyRequest`](../../doc/models/free-busy-request.md) | Body, Required | Request body for query free-busy information. |

## Requires scope

### oauth2

`https://www.googleapis.com/auth/calendar`, `https://www.googleapis.com/auth/calendar.readonly`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`FreeBusyResponse`](../../doc/models/free-busy-response.md).

## Example Usage

```java
FreeBusyRequest body = new FreeBusyRequest.Builder(
    DateTimeHelper.fromRfc8601DateTime("2024-01-15T09:00:00Z"),
    DateTimeHelper.fromRfc8601DateTime("2024-01-15T09:00:00Z"),
    Arrays.asList(
        new FreeBusyRequestItem.Builder(
            "primary"
        )
        .build()
    )
)
.timeZone("America/New_York")
.groupExpansionMax(50)
.calendarExpansionMax(25)
.build();

freeBusyApi.queryFreeBusyAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ErrorResponseError1Exception) {
        ErrorResponseError1Exception errorResponseError1Exception = (ErrorResponseError1Exception) cause;
        errorResponseError1Exception.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "kind": "calendar#freeBusy",
  "timeMin": "2024-01-15T09:00:00Z",
  "timeMax": "2024-01-15T09:00:00Z"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request — invalid parameters or request body. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 401 | Authentication required or credentials are invalid. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |

