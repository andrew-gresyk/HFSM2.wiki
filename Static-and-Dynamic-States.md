Starting from version **[1.2](../releases/tag/1_2)**, **HFSM2** supports two kinds of states: **static** and **dynamic**.

# Static States

Static states are created, destroyed and exist for the duration of FSM **instance lifetime**.

Useful for retaining information within the state, e.g. for tracking activation statistics and holding **persistent data**.

# Dynamic States

Dynamic states are created right before `State::enter()` and destroyed immediately after `State::exit()`.

Can be used to implement **RAII-style** resource management.

# Guards

The only difference in the operation of static and dynamic states from the point of view of a user are entry guards.

### Static States

Static states use `void State::entryGuard(GuardControl&)` method of the state.

### Dynamic States

Dynamic states cannot use a method entry guard, since entry guard needs to execute **before** the dynamic state is constructed (which happens only at `void enter(PlanControl&)`).

For this reason, dynamic states use the specialization of the `template <typename TState> struct Guard;`:

```cpp
namespace hfsm2 {
   template <>
   struct Guard<test_dynamic::A_2> {
      static void execute(test_dynamic::FSM::GuardControl& control) {
         // ..
      }
   };
}
```

# Syntax

Type | Simple Base | Injection Base | Entry Guards
--- | --- | --- | ---
Static  | FSM::State<br>FSM::StaticState | FSM::StateT<><br>FSM::StaticStateT<> | FSM::State::entryGuard(GuardControl&)
Dynamic | FSM::DynamicState | FSM::DynamicStateT<> | hfsm2::Guard<>::execute(GuardControl&)

# Example

```cpp
using M = hfsm2::Machine;

using FSM = M::PeerRoot<
                struct Static,
                struct Dynamic
            >;

struct Static
    : FSM::StaticState // or FSM::State
{
     Static() {}
    ~Static() {}
};

struct Dynamic
    : FSM::DynamicState
{
     Dynamic() {}
    ~Dynamic() {}
};

{
    FSM::Instance machine;         // Static::Static()
    machine.changeTo<Dynamic>();
    machine.update();              // Dynamic::Dynamic()
}                                  // Dynamic::~Dynamic(), Static::~Static()
```

## See Also

[test_dynamic.cpp](https://github.com/andrew-gresyk/HFSM2/blob/master/test/test_dynamic.cpp)