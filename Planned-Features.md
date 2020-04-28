# Multiplayer Support

General FSM replication, for both incremental sync and late joining client cases.

# Selector Region

```cpp
using FSM = M::Root<Selector,
                State0,
                State1>;

struct Selector : FSM::State {
    uint8_t select() const {
        if (blah)
            return 0; // activate sub-state 'State0'
        else
            return 1; // activate sub-state 'State1'
    }
};
```

# Build Optimizations

Put some heavy advanced features (e.g. utility-based sub-state selection) under conditional compilation.