# Transition Payloads

1. [Transitions](../wiki/Basic-Transitions) can have payloads.

1. Only one payload type can be set for the entire FSM instance.

1. Payload versions of transition methods accept either const or rvalue references.

## Tests

- [test_transitions_payloads](../blob/master/test/test_transitions_payloads.cpp)
- [test_plans_payloads](../blob/master/test/test_plans_payloads.cpp)

## [Instance Configuration](../wiki/Configuration-Instance)

1. Set payload type:

    ```cpp
    using Config = ffsm2::Config
                        ::PayloadT<T>;

    using M = ffsm2::MachineT<Config>;
    ```

## Instance and `FullControl` / `GuardControl` methods

|Method|Description|
|-|-|
|`void Plan::changeWith(const StateID, const Payload&);`<br>`void Plan::changeWith<TOrigin>(const Payload&);`|Default transition<br>with `const` [payload](../wiki/Advanced-Transition-Payloads)|
|`void Plan::changeWith(const StateID, Payload&&);`<br>`void Plan::changeWith<TOrigin>(Payload&&);`|Default transition<br>with moved [payload](../wiki/Advanced-Transition-Payloads)|
