# Instance Methods

|Method|Description|
|-|-|
|`static StateID Root::stateId<TState>();`|Query `StateID` for a state type|
|`Context& Root::context();`<br>`const Context& Root::context() const;`|Access [context](../wiki/Basic-Context)|
|`void Root::setContext(const Context&);`<br>`void Root::setContext(Context&& context);`|Set [context](../wiki/Basic-Context)|
|`void Root::enter();`<br>`void Root::exit();`|Optional [manual activation](../wiki/Advanced-Manual-Activation)<br>[and deactivation](../wiki/Advanced-Manual-Activation)|
|`void Root::update();`|Trigger recursive update cycle on active states,<br>and execute any queueued [transitions](../wiki/Basic-Transitions)|
|`void Root::react<TEvent>(const TEvent&);`|Trigger recursive event reaction cycle on active states,<br>and execute any queueued [transitions](../wiki/Basic-Transitions)|
|`void Root::changeTo<TState>()`<br>`void Root::changeTo(const StateID);`|Enqueue [transition](../wiki/Basic-Transitions) (will be executed during<br>the next `update()` or `react()`)|
|`void Root::changeWith<TState>(const TPayload&);`<br>`void Root::changeWith(StateID, const TPayload&);`|Enqueue [transition](../wiki/Basic-Transitions) with `const` [payload](../wiki/Advanced-Transition-Payloads)|
|`void Root::changeWith<TState>(TPayload&&);`<br>`void Root::changeWith(StateID, TPayload&&);`|Enqueue [transition](../wiki/Basic-Transitions) with moved [payload](../wiki/Advanced-Transition-Payloads)|
|`bool Root::isActive<TState>() const;`<br>`bool Root::isActive(const StateID) const;`|Query if state is active|
|`TState& Root::access<TState>();`<br>`const TState& Root::access<TState>() const;`|Access `TState` data|
|`void Root::save(SerialBuffer& buffer) const;`<br>`void Root::load(const SerialBuffer& buffer);`|[Serialization](../wiki/Advanced-Serialization)|
|`const Transition& Root::previousTransition() const;`<br>`void Root::replayEnter(const StateID);`<br>`bool Root::replayTransition(const StateID);`|[Replication](../wiki/Advanced-Replication)|
|`Root::Root(Context&, Logger* const);`<br>`void Root::attachLogger(Logger* const);`|[Logging](../wiki/Basic-Logging)|
