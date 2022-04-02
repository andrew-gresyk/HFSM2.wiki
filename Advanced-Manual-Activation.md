# Manual Activation

1. By default, FSM instance is activated in its constructor and deactivated in destructor.

1. In some cases, it's useful to keep constructed FSM instance un-activated, and wait for an appropriate moment.

1. For example, for implementing a [ROLE_SimulatedProxy](https://docs.unrealengine.com/4.27/en-US/InteractiveExperiences/Networking/Actors/Roles/) actor in [UE4](https://www.unrealengine.com/).

## [Instance Configuration](../wiki/Configuration-Instance)

1. Enable manual activation:

    ```cpp
    using Config = ffsm2::Config
                        ::ManualActivation;
                        
    using M = ffsm2::MachineT<Config>;
    ```

## [Instance Methods](../wiki/Basic-Instance-Methods)

|Method|Description|
|-|-|
|`void Instance::enter();`|Activate instance|
|`void Instance::exit();`|Deactivate instance|
