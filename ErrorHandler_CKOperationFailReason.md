# ErrorHandler.CKOperationFailReason

The reason of CloudKit failure could be classified into following 8 cases

``` swift
public enum CKOperationFailReason
```

## Enumeration Cases

### `changeTokenExpired`

``` swift
case changeTokenExpired
```

### `network`

``` swift
case network
```

### `quotaExceeded`

``` swift
case quotaExceeded
```

### `partialFailure`

``` swift
case partialFailure
```

### `serverRecordChanged`

``` swift
case serverRecordChanged
```

### `shareRelated`

``` swift
case shareRelated
```

### `unhandledErrorCode`

``` swift
case unhandledErrorCode
```

### `unknown`

``` swift
case unknown
```
