# Channels

Manage push notification channels.

```java
ChannelsApi channelsApi = client.getChannelsApi();
```

## Class Name

`ChannelsApi`


# Stop Channel

Stops receiving push notifications for the specified channel. This is required to clean up channels created by the watchEvents operation.

```java
CompletableFuture<ApiResponse<Void>> stopChannelAsync(
    final StopChannelRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`StopChannelRequest`](../../doc/models/stop-channel-request.md) | Body, Required | Request body for stop a notification channel. |

## Requires scope

### oauth2

`https://www.googleapis.com/auth/calendar`, `https://www.googleapis.com/auth/calendar.events`, `https://www.googleapis.com/auth/calendar.readonly`

## Response Type

`void`

## Example Usage

```java
StopChannelRequest body = new StopChannelRequest.Builder(
    "abc123",
    "abc123"
)
.build();

channelsApi.stopChannelAsync(body).thenAccept(result -> {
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad request — invalid parameters or request body. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 401 | Authentication required or credentials are invalid. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 403 | Insufficient permissions for the requested resource. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |
| 404 | The requested resource was not found. | [`ErrorResponseError1Exception`](../../doc/models/error-response-error-1-exception.md) |

