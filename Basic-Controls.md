# Controls

1. `Control` arguments are passed into all [state methods](../wiki/Basic-State-Methods) to provide a point through which a state can interact with the FSM instance, e.g. initiating [transitions](../wiki/Basic-Transitions) to other states or regions.

1. There are three controls (`PlanControl`, `FullControl` and `GuardControl`), each of which has move allowed functionality than the previous one.

## [State Methods](../wiki/Basic-State-Methods)

|Method|Description|
|-|-|
|`void State::enter(PlanControl&);`<br>`void State::reenter(PlanControl&);`<br>`void State::exit(PlanControl&);`|On activation<br>On re-activation<br>On deactivation|
|`void State::update(FullControl&);`<br>`void State::react<TEvent>(const TEvent&, FullControl&);`|Update active states<br>Let active state to react to event|
|`void State::entryGuard(GuardControl&);`<br>`void State::exitGuard(GuardControl&);`|Entry guard<br>Exit guard|

## `PlanControl`

|Method|Description|
|-|-|
|`static StateID PlanControl::stateId<TState>();`|Query ID for a state type|
|`Context& PlanControl::context();`<br>`const Context& PlanControl::context() const;`|Access [context](../wiki/Basic-Context)|
|`Context& PlanControl::_();`<br>`const Context& PlanControl::_() const;`|Alternative access [context](../wiki/Basic-Context) |
|`CPlan PlanControl::plan() const;`<br>`Plan PlanControl::plan();`|Access `const` [plan](../wiki/Advanced-Plans)<br>Access mutable [plan](../wiki/Advanced-Plans)|
|`const Transition& PlanControl::request() const;`|Query current transition request|
| `const Transition& PlanControl::previousTransitions() const;`|Access the [last processed transition](../wiki/Advanced-Transition-History)|

## `FullControl` (includes everything from `PlanControl`)

|Method|Description|
|-|-|
|`void FullControl::changeTo(const StateID);`<br>`void FullControl::changeTo<TState>();`|Initiate a transition|
|`void FullControl::changeWith(const StateID, const Payload&);`<br>`void FullControl::changeWith(const StateID, Payload&&);`<br>`void FullControl::changeWith<TState>(const Payload&);`<br>`void FullControl::changeWith<TState>(Payload&&);`|Initiate a transition with a [payload](../wiki/Advanced-Transition-Payloads)|
|`void FullControl::succeed();`<br>`void FullControl::fail();`|Succeed or fail a [task](../wiki/Advanced-Plans)|

## `GuardControl` (includes everything from `FullControl`)

|Method|Description|
|-|-|
|`const Transition& FullControl::currentTransitions() const;`<br>`const Transition& FullControl::pendingTransition() const;`|Query current transition<br>Query pending transition|
|`void FullControl::cancelPendingTransition();`|Cancel pending transition|
