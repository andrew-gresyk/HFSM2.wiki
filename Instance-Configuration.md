# Instance Configuration

1. FSM instance is configured by defining `Config` type, and passing it into `hfsm2::MachineT<TConfig>`:

    ```cpp
    using Config = hfsm2::Config;
    using M = hfsm2::MachineT<Config>;
    ```

1. Multiple `hfsm2::Config` sub-types can be combined together:

    ```cpp
    using Config = hfsm2::Config
                        ::ContextT<TC>
                        ::ManualActivation
                        ::PayloadT<TP>;
    ```

## Configuration Settings

1. Set [context](../wiki/Basic-Context)

    ```cpp
    Config::ContextT<>
    ```

1. Enable [manual activation](../wiki/Advanced-Manual-Activation)

    ```cpp
    Config::ManualActivation
    ```

1. Change [event processing order](../wiki/Advanced-Event-Processing-Order)

    ```cpp
    Config::BottomUpReactions
    ```

1. Set [transition](../wiki/Basic-Transitions) destination substitution limit

    ```cpp
    Config::SubstitutionLimitN<>
    ```

1. Set `Rank` type for [utility theory](../wiki/Advanced-Utility-Theory) transitions

    ```cpp
    Config::RankT<>
    ```

1. Set `Utility` type for [utility theory](../wiki/Advanced-Utility-Theory) transitions

    ```cpp
    Config::UtilityT<>
    ```

1. Provide custom RNG for [utility theory](../wiki/Advanced-Utility-Theory) transitions

    ```cpp
    Config::RandomT<>
    ```

1. Set maximum number of tasks across all [plans](../wiki/Advanced-Plans) of the FSM instance

    ```cpp
    Config::TaskCapacityN<uint16_t>
    ```

1. Enable [transition](../wiki/Basic-Transitions) [payloads](../wiki/Advanced-Transition-Payloads)

    ```cpp
    Config::PayloadT<Type>
    ```