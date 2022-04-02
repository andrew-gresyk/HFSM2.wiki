# Logging

1. Inherit a class from `LoggerInterface` to implement a custom logging solution.

## Tests

- [tools](../blob/master/test/tools.hpp)

## [Feature Macros](../wiki/Configuration-Feature-Macros)

1. Enable logging support:

    ```cpp
    #define FFSM2_ENABLE_LOG_INTERFACE
    ```

1. Log **all** state methods, not just the user-overriden ones:

    ```cpp
    #define FFSM2_ENABLE_VERBOSE_DEBUG_LOG
    ```

## `LoggerInterface`

|Method|Description|
|-|-|
|`virtual void recordMethod(Context&, const StateID, const Method);`|Record [state method](../wiki/Basic-State-Methods) call|
|`virtual void recordTransition(Context&, const StateID, const StateID);`|Record successful [transitions](../wiki/Basic-Transitions)|
|`virtual void recordTaskStatus(Context&, const StateID, const StatusEvent);`<br>`virtual void recordPlanStatus(Context&, const StatusEvent);`|Record [task or plan](../wiki/Advanced-Plans) status|
|`virtual void recordCancelledPending(Context&, const StateID);`|Record a cancelled pending [transition](../wiki/Basic-Transitions)|

## [Instance Methods](../wiki/Basic-Instance-Methods)

|Method|Description|
|-|-|
|`Root::Root(const Context&, LoggerInterface* const);`|Construct an instance with logger attached|
|`void Root::attachLogger(LoggerInterface* const);`|Attach logger after construction|
