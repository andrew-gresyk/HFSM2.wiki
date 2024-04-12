# Feature Macros

Heavy features are disabled by default to speed up builds and reduce memory footprint, and can be explicitly enabled if needed.

`#define` these before `#include <hfsm2/machine.hpp>`.

---

## Feature Macros

1. Enable everything:

    ```cpp
    #define HFSM2_ENABLE_ALL
    ```

1. Enable per-state debug info for Visual Studio .natvis:

    ```cpp
    #define HFSM2_ENABLE_DEBUG_STATE_TYPE
    ```

1. Enable [plans](../wiki/Advanced-Plans) support:

    ```cpp
    #define HFSM2_ENABLE_PLANS
    ```

1. Enable [serialization](../wiki/Advanced-Serialization):

    ```cpp
    #define HFSM2_ENABLE_SERIALIZATION
    ```

1. Enable [structure report](../wiki/Advanced-Structure-Report):

    ```cpp
    #define HFSM2_ENABLE_STRUCTURE_REPORT
    ```

1. Enable [transition history](../wiki/Advanced-Transition-History) reporting:

    ```cpp
    #define HFSM2_ENABLE_TRANSITION_HISTORY
    ```

1. Enable [utility theory](../wiki/Advanced-Utility-Theory)-based transitions:

    ```cpp
    #define HFSM2_ENABLE_UTILITY_THEORY
    ```

1. Enable [logging](../wiki/Basic-Logging) support:

    ```cpp
    #define HFSM2_ENABLE_LOG_INTERFACE
    #define HFSM2_ENABLE_VERBOSE_DEBUG_LOG
    ```