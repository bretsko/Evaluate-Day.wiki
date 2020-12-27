# ErrorHandler

This struct helps you handle all the CKErrors and has been updated to the current Apple documentation(12/15/2017):​
https:​//developer.apple.com/documentation/cloudkit/ckerror.code

``` swift
public struct ErrorHandler
```

## Methods

### `resultType(with:)`

``` swift
public func resultType(with error: Error?) -> CKOperationResultType
```

### `retryOperationIfPossible(retryAfter:block:)`

``` swift
public func retryOperationIfPossible(retryAfter: Double, block: @escaping () -> Void)
```
