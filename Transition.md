# Transition

``` swift
open class Transition: NSObject, TransitionAnimationsProtocol
```

## Inheritance

`NSObject`, [`TransitionAnimationsProtocol`](/TransitionAnimationsProtocol), `UIViewControllerAnimatedTransitioning`, `UIViewControllerTransitioningDelegate`

## Initializers

### `init(animationDuration:)`

``` swift
public init(animationDuration duration: TimeInterval)
```

### `init()`

``` swift
public override init()
```

## Properties

### `transitionDuration`

Transition animation duration. Default 0.3 seconds

``` swift
var transitionDuration: TimeInterval = 0.3
```

### `transitionContext`

``` swift
var transitionContext: UIViewControllerContextTransitioning!
```

### `containerView`

View where transition is happening

``` swift
var containerView: UIView!
```

### `toViewController`

Destination view controller

``` swift
var toViewController: UIViewController!
```

### `fromViewController`

Source view controller

``` swift
var fromViewController: UIViewController!
```

### `isPresenting`

The presentation animation in action

``` swift
var isPresenting: Bool = true
```

### `ownerController`

Owner view controller. Usualy equal source view controller

``` swift
var ownerController: UIViewController!
```

## Methods

### `prepareTransition()`

Override this method to initialize your class internal variables. For example:​ Gesture recognizer

``` swift
open func prepareTransition()
```

### `transitionDuration(using:)`

``` swift
public func transitionDuration(using transitionContext: UIViewControllerContextTransitioning?) -> TimeInterval
```

### `animateTransition(using:)`

``` swift
public func animateTransition(using context: UIViewControllerContextTransitioning)
```

### `animationController(forPresented:presenting:source:)`

``` swift
public func animationController(forPresented presented: UIViewController, presenting: UIViewController, source: UIViewController) -> UIViewControllerAnimatedTransitioning?
```

### `animationController(forDismissed:)`

``` swift
public func animationController(forDismissed dismissed: UIViewController) -> UIViewControllerAnimatedTransitioning?
```

### `interactionControllerForPresentation(using:)`

``` swift
public func interactionControllerForPresentation(using animator: UIViewControllerAnimatedTransitioning) -> UIViewControllerInteractiveTransitioning?
```

### `interactionControllerForDismissal(using:)`

``` swift
public func interactionControllerForDismissal(using animator: UIViewControllerAnimatedTransitioning) -> UIViewControllerInteractiveTransitioning?
```

### `presentationController(forPresented:presenting:source:)`

``` swift
public func presentationController(forPresented presented: UIViewController, presenting: UIViewController?, source: UIViewController) -> UIPresentationController?
```

### `beginInteractivePresentationTransition(from:completion:)`

``` swift
public func beginInteractivePresentationTransition(from: UIViewController, completion: (() -> Void)?)
```

### `updateInteractivePresentationTransition(_toProgress:)`

``` swift
public func updateInteractivePresentationTransition(_toProgress progress: CGFloat)
```

### `cancelInteractivePresentationTransaction()`

``` swift
public func cancelInteractivePresentationTransaction()
```

### `finishInteractivePresentationTrasition()`

``` swift
public func finishInteractivePresentationTrasition()
```

### `beginInteractiveDismissalTransition(completion:)`

``` swift
public func beginInteractiveDismissalTransition(completion: (() -> Void)?)
```

### `updateInteractiveDismissalTransaction(_toProgress:)`

``` swift
public func updateInteractiveDismissalTransaction(_toProgress progress: CGFloat)
```

### `cancelInteractiveDismissalTransaction()`

``` swift
public func cancelInteractiveDismissalTransaction()
```

### `finishInteractiveDismissalTransaction()`

``` swift
public func finishInteractiveDismissalTransaction()
```
