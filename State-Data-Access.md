Starting from version **[1.1](../releases/tag/1_1)**, it is possible to access state data directly.

# Syntax

```cpp
template <TState>
TState& FSM::Instance::access();
```

# Example

```cpp
using M = hfsm2::Machine;

using FSM = M::PeerRoot<
                struct State1,
                struct State2
            >;

struct State1
    : FSM::State
{
    int state1Data;
};

struct State2
    : FSM::State
{
    float state2Data;
};

{
    FSM::Instance machine;
    machine.access<State1>().state1Data = 4;
    machine.access<State2>().state2Data = 45.032f;
}
```

## See Also

[test_access.cpp](https://github.com/andrew-gresyk/HFSM2/blob/master/test/test_access.cpp)