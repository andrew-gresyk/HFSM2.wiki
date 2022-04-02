# Transition History

1. This API can be used for implementing iterative replication.

## Tests

- [test_replication](../blob/master/test/test_replication.cpp)

## [Feature Macros](../wiki/Configuration-Feature-Macros)

1. Enable transition history support:

    ```cpp
    #define FFSM2_ENABLE_TRANSITION_HISTORY
    #include <ffsm2/machine.hpp>
    ```

## [Instance Methods](../wiki/Basic-Instance-Methods)

|Method|Description|
|-|-|
|`const Transition& previousTransition() const`|Access state data|
|`bool replayTransition(const StateID);`|Access state data|
