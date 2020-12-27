# ErrorHandler.CKOperationResultType

We could classify all the result that CKOperation returns into the following five CKOperationResultTypes

``` swift
public enum CKOperationResultType
```

## Enumeration Cases

### `success`

``` swift
case success
```

### `retry`

``` swift
case retry(afterSeconds: Double, message: String)
```

### `chunk`

``` swift
case chunk
```

### `recoverableError`

``` swift
case recoverableError(reason: CKOperationFailReason, message: String)
```

### `fail`

``` swift
case fail(reason: CKOperationFailReason, message: String)
```
