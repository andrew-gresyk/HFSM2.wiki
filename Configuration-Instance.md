# Instance Configuration

1. FSM instance is configured by defining `Config` type, and passing it into `ffsm2::MachineT<TConfig>`:

    ```cpp
    using Config = ffsm2::Config;
    using M = ffsm2::MachineT<Config>;
    ```

1. Multiple `ffsm2::Config` sub-types can be combined together:

    ```cpp
    using Config = ffsm2::Config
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

1. Set [transition](../wiki/Basic-Transitions) destination substitution limit

    ```cpp
    Config::SubstitutionLimitN<>
    ```

1. Set maximum number of tasks across all [plans](../wiki/Advanced-Plans) of the FSM instance

    ```cpp
    Config::TaskCapacityN<uint16_t>
    ```

1. Enable [transition](../wiki/Basic-Transitions) [payloads](../wiki/Advanced-Transition-Payloads) (if not `void`)

    ```cpp
    Config::PayloadT<Type>
    ```
