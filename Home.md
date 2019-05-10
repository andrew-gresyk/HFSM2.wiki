# [hfsm.dev](https://hfsm.dev) API Cheat Sheet

## Globals

### ```Machine``` and ```MachineT<>```

Using default settings:

```cpp
using M = hfsm2::Machine;
```

Customizable version:

```cpp
using M = hfsm2::MachineT<
              TContext,                // data shared between states and external code
              Config<>,                // optional: config, see below
              TPayload                 // optional: transition payload
          >;
```

### ```Config<>```

```cpp
hfsm2::Config<
    TUtility,                          // optional: customizable Expected Utility Value type (default: float)
    NMaxPlanTasks,                     // optional: max number of plans' entries across the entire FSM (default: 2x number of sub-states in all regions)
    NMaxSubstitutions = 4              // optional: max number of guard substitutions
>
```

## Regions

| Type | Root | Headless Root | Region | Headless Region | 
| - | - | - | - | - |
| Composite | ```M::Root<THead,```<br>```    TSubStates>``` | ```M::PeerRoot<```<br>```    TSubStates>``` | ```M::Composite<THead,```<br>```    TSubStates>``` | ```M::CompositePeers<```<br>```    TSubStates>``` |
