1. Include HFSM2 header:

```cpp
#include <hfsm2/machine.hpp>
```

2. Define interface class between the state machine and its host
(also ok to use the host object itself):

```cpp
struct Context {
    bool powerOn;
};
```

3. For goodness sake, please don't do:

```cpp
// using namesplace hfsm2;
```

4. (Optional, recommended) Typedef hfsm2::Machine for convenience:

```cpp
using M = hfsm2::MachineT<Context>;
```

5. Declare state machine structure:

Option 1 - with forward declared states:

```cpp
struct Off;
struct On;
struct Red;
struct Yellow;
struct Green;
struct Done;

using FSM = M::PeerRoot<
                // initial state
                Off,
                // sub-machine region with a head state (On) and and 3 sub-states
                M::Composite<On,
                    // initial state of the region, will be activated with the it
                    Red,
                    Yellow,
                    Green
                >,
                Done
            >;
```

Option 2 - with a helper macro (don't forget to `#undef` it afterwards!):

```cpp
#define S(s) struct s

using FSM = M::PeerRoot<
                // initial state
                S(Off),
                // sub-machine region with a head state (On) and and 3 sub-states
                M::Composite<S(On),
                    // initial state of the region, will be activated with the it
                    S(Red),
                    S(Yellow),
                    S(Green)
                >,
                S(Done)
            >;

#undef S
```

6. (Optional) Define events to have external code interact with your state machine directly:

```cpp
struct SomeEvent { /* ... */ };
```

7. Define states and override any or all of the optional state methods:

```cpp
struct Off
    // necessary boilerplate!
    : FSM::State
{
    // called before state activation, use to re-route transitions
    void guard(FullControl& control) {
        // access context data
        if (control.context().powerOn)
            // initiate an immediate transition into 'On' region
            control.changeTo<On>();
    }
};

// region's head state is active for the entire duration of the region being active
struct On
    : FSM::State
{
    // called on state activation
    void enter(PlanControl& control) {
        // access the plan for the region
        auto plan = control.plan();

        // sequence plan steps, executed when the previous state succeeds
        plan.add<Red, Yellow>();
        plan.add<Yellow, Green>();
        plan.add<Green, Yellow>();
        plan.add<Yellow, Red>();
    }

    // called on state deactivation
    void exit(PlanControl& control) { /* ... */ }

    // called on the successful completion of all plan steps
    void planSucceeded(FullControl& control) {
        // we're done here
        control.changeTo<Done>();
    }

    // called if any of the plan steps fails
    void planFailed(FullControl& control) { /* ... */ }
};

struct Red
    : FSM::State
{
    // called on periodic state machine updates
    void update(FullControl& control) {
        // notify successful completion of the plan step
        // plan will advance to the 'Yellow' state
        control.succeed();
    }
};

struct Yellow
    : FSM::State
{
    void update(FullControl& control) {
        // plan will advance to the 'Green' state on the first entry
        // and 'Red' state on the second one
        control.succeed();
    }
};

struct Green
    : FSM::State
{
    // called on external events
    // it's possible to have multiple 'react()' methods, covering multiple events
    template <typename TEvent>
    void react(const TEvent&, FullControl& control) {
        // can also notify successful completion on external event too
        control.succeed();
    }
};

struct Done
    : FSM::State
{};
```

8. Write the client code to use your new state machine:

```cpp
int main() {
```

9. Create context and state machine instances:

```cpp
    Context context;
    FSM fsm(context);
```

10. Kick off periodic updates:

```cpp
    context.powerOn = true;

    // API to check if a state is active
    while (!fsm.isActive<Green>())
        fsm.update();
```

11. (Optional) Handle your special events:

```cpp
    // gentle push for 'Green' state to yield to 'Yellow'
    machine.react(SomeEvent{});
```

12. Keep updating state machine until it's done:

```cpp
    // more updates
    while (!fsm.isActive<Off>())
        fsm.update();

    return 0;
}
```