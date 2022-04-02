# Feature Macros

1. Heavy features are disabled by default to speed up builds and reduce memory footprint, and can be explicitly enabled if needed.

---

## Feature Macros

1. Per-state debug info for Visual Studio .natvis

    ```cpp
    #define FFSM2_ENABLE_DEBUG_STATE_TYPE
    ```

1. [Plans](../wiki/Advanced-Plans)

    ```cpp
    #define FFSM2_ENABLE_PLANS`
    ```

1. [Serialization](../wiki/Advanced-Serialization)

    ```cpp
    #define FFSM2_ENABLE_SERIALIZATION`
    ```

1. [Transition History](../wiki/Advanced-Transition-History)

    ```cpp
    #define FFSM2_ENABLE_TRANSITION_HISTORY`
    ```

1. [Logging](../wiki/Basic-Logging)

    ```cpp
    #define FFSM2_ENABLE_LOG_INTERFACE`
    #define FFSM2_ENABLE_VERBOSE_DEBUG_LOG`
    ```
