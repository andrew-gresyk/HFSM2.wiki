# State Methods

1. All state methods are optional

1. All state methods take three different types of **control**s, each of which has different allowed functionality on it.

1. Event reaction methods have to cover all event types.

## Tests

- [test_contexts](../blob/master/test/test_contexts.cpp)

## State Methods

|Method|Description|
|-|-|
|`void State::enter(PlanControl&);`<br>`void State::reenter(PlanControl&);`<br>`void State::exit(PlanControl&);`|Activation,<br>reactivation,<br>deactivation (executed upon successful transition)|
|`void State::update(FullControl&);`<br>`void State::react<TEvent>(const TEvent&, FullControl&);`|Update active states<br>Let active state to react to event|
|`void State::entryGuard(GuardControl&);`<br>`void State::exitGuard(GuardControl&);`|Guards, invoked before a transition is actualized|

## Region Head Methods

|Method|Description|
|-|-|
|`void State::planSucceeded(FullControl&);`<br>`void State::planFailed(FullControl&);`|[Plans](../wiki/Advanced-Plans) success / failure reactions for region|
