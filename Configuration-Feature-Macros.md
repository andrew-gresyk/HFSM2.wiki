# Feature Macros

Heavy features are disabled by default to speed up builds and reduce memory footprint, and can be explicitly enabled if needed.

`#define` these before `#include <hfsm2/machine.hpp>`.

---

## Feature Macros

1. Enable everything:

    ```cpp
    #define HFSM2_ENABLE_ALL
    ```

1. Per-state debug info for Visual Studio .natvis:

    ```cpp
    #define HFSM2_ENABLE_DEBUG_STATE_TYPE
    ```

1. [Plans](../wiki/Advanced-Plans):

    ```cpp
    #define HFSM2_ENABLE_PLANS
    ```

1. [Serialization](../wiki/Advanced-Serialization):

    ```cpp
    #define HFSM2_ENABLE_SERIALIZATION
    ```

1. [Structure Report](../wiki/Advanced-Structure-Report):

    ```cpp
    #define HFSM2_ENABLE_STRUCTURE_REPORT
    ```

1. [Transition History](../wiki/Advanced-Transition-History):

    ```cpp
    #define HFSM2_ENABLE_TRANSITION_HISTORY
    ```

1. [Utility Theory](../wiki/Advanced-Utility-Theory):

    ```cpp
    #define HFSM2_ENABLE_UTILITY_THEORY
    ```

1. [Logging](../wiki/Basic-Logging):

    ```cpp
    #define HFSM2_ENABLE_LOG_INTERFACE
    #define HFSM2_ENABLE_VERBOSE_DEBUG_LOG
    ```