# State Access

1. States themselves are contained within an FSM instance, and the following API allowes access to their data.

## Tests

- [test_access](../blob/master/test/test_access.cpp)

## [Instance Methods](../wiki/Basic-Instance-Methods)

|Method|Description|
|-|-|
|`TState& Instance::access<TState>();`<br>`const TState&Instance::access<TState>() const;`|Access state data|
