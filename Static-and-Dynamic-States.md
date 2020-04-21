Starting from version **[1.2](../releases/tag/1_2)**, **HFSM2** supports two kinds of states: **static** and **dynamic**.

# Static States

Static states are created, destroyed and exist for the duration of FSM instance lifetime.

Useful for retaining information within the state, e.g. for tracking activation statistics and holding persistent data.

# Dynamic States

Dynamic states are created right before `State::enter()` and destroyed immediately after `State::exit()`.

Can be used to implement RAII-style resource management.

# Syntax

Type | Simple Base | Injection Base
--- | --- | ---
Static  | FSM::State<br>FSM::StaticState | FSM::StateT<><br>FSM::StaticStateT<>
Dynamic | FSM::DynamicState | FSM::DynamicStateT<>

# Example

```cpp
using M = hfsm2::Machine;

using FSM = M::PeerRoot<
                struct Static,
                struct Dynamic
            >;

struct Static
    : FSM::StaticState // or FSM::State
{
     Static() {}
    ~Static() {}
};

struct Dynamic
    : FSM::DynamicState
{
     Dynamic() {}
    ~Dynamic() {}
};

{
    FSM::Instance machine;         // Static::Static()
    machine.changeTo<Dynamic>();
    machine.update();              // Dynamic::Dynamic()
}                                  // Dynamic::~Dynamic(), Static::~Static()
```

## See Also

[test_dynamic.cpp](https://github.com/andrew-gresyk/HFSM2/blob/master/test/test_dynamic.cpp)