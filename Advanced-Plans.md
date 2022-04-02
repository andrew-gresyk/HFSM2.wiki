# Plans

1. Plans are sequences of [transitions](../wiki/Basic-Transitions).

1. Plans are attached to regions.

1. Planned transitions link origin and destination states.

1. Planned transitions can have [payloads](../wiki/Advanced-Transition-Payloads).

1. Planned transitions are triggered when origin state succeeds.

## Tests

- [test_plans](../blob/master/test/test_plans.cpp)
- [test_plans_payloads](../blob/master/test/test_plans_payloads.cpp)
- [test_plans_verbose](../blob/master/test/test_plans_verbose.cpp)

## [Feature Macros](../wiki/Configuration-Feature-Macros)

1. Enable plan support

    ```cpp
    #define FFSM2_ENABLE_PLANS
    #include <ffsm2/machine.hpp>
    ```

## [Instance Configuration](../wiki/Configuration-Instance)

1. Set maximum number of tasks across all plans of the FSM instance

    ```cpp
    using Config = ffsm2::Config
                        ::TaskCapacityN<N>;

    using M = ffsm2::MachineT<Config>;
    ```

## [Control](../wiki/Basic-Controls) Methods

|Method|Description|
|-|-|
|`CPlan PlanControl::plan() const;`<br>`Plan PlanControl::plan();`|`Access constant plan`<br>`Access mutable  plan`|
|`void PlanControl::succeed();`<br>`void PlanControl::fail();`|`Called when all [Plans](../wiki/Advanced-Plans) tasks succeeded`<br>`Called when all plan tasks failed`|

## Plan Methods

|Method|Description|
|-|-|
|`operator CPlan::bool() const;`|Check if plan isn't empty|
|`CIterator CPlan::first() const;`<br>`Iterator Plan::first();`|Range-based `for` loop<br>iteration over plan tasks|
|`void Plan::clear();`|Clear plan|
|`bool Plan::change(const StateID, const StateID);`<br>`bool Plan::change<TOrigin>(const StateID);`<br>`bool Plan::change<TOrigin, TDestination>();`|Append a default transition<br>to the plan|
|`bool Plan::changeWith(const StateID, const StateID, const Payload&);`<br>`bool Plan::changeWith<TOrigin>(const StateID, const Payload&);`<br>`bool Plan::changeWith<TOrigin, TDestination>(const Payload&);`|Append a default transition<br>with `const` [payload](../wiki/Advanced-Transition-Payloads)|
|`bool Plan::changeWith(const StateID, const StateID, Payload&&);`<br>`bool Plan::changeWith<TOrigin>(const StateID, Payload&&);`<br>`bool Plan::changeWith<TOrigin, TDestination>(Payload&&);`|Append a default transition<br>with moved [payload](../wiki/Advanced-Transition-Payloads)|
