# Transitions

1. [Transition](../wiki/Basic-Transitions) methods are available on:

    - FSM instance: `Root` and `PeerRoot`
    - Controls: `FullControl` and `GuardControl`

1. [Transition](../wiki/Basic-Transitions) destinations arguments can be either state type or StateID

    ```cpp
    void Root::changeTo<TState>();
    void Root::changeTo(StateID);
    ```

1. [Transitions](../wiki/Basic-Transitions) can have [payloads](../wiki/Advanced-Transition-Payloads)

## Tests

- [test_transitions](../blob/master/test/test_transitions.cpp)
- [test_transitions_payloads](../blob/master/test/test_transitions_payloads.cpp)
- [test_transitions_verbose](../blob/master/test/test_transitions_verbose.cpp)

## [Instance Methods](../wiki/Basic-Instance-Methods)

|Method|Description|
|-|-|
|`void Root::changeTo<TState>();`<br>`void Root::changeTo(StateID);`|Default transition|

## [`FullControl` / `GuardControl`](../wiki/Basic-Controls) Methods

|Method|Description|
|-|-|
|`void FullControl::changeTo<TState>();`<br>`void FullControl::changeTo(StateID);`|Default transition|
