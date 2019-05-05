# Transitions within Hierarchy

**Transitions** in [hfsm.dev](https://hfsm.dev) can be made from any **state** or **region** to any other identified by its **type**.

## Transitions into States

The simplest form of **transition** does the following:

1. Find **common parent** region for both **origin** and **destination**
1. Deactivate **origin** branch
1. Activate **destination** branch

### Example:

```cpp
using M = hfsm2::Machine;

using FSM = M::PeerRoot<
                struct Origin,
                struct Destination
            >;

struct Origin      : FSM::State {};
struct Destination : FSM::State {};

FSM::Instance fsm;
assert(fsm.isActive<Origin>());

fsm.changeTo<Destination>();
assert(fsm.isActive<Destination>());
```

---

## Transitions into Regions

In addition to what transition into a **state** does, transition into a **region** also activates its **sub-states**.

The number and the order of activated **sub-states** depends on the types of **transition** and **region**.

### Example:

```cpp
using M = hfsm2::Machine;

using FSM = M::PeerRoot<
                struct Origin,
                M::Composite<struct Destination,
                    struct SubState1,
                    struct SubState2
                >
            >;

struct Origin      : FSM::State {};
struct Destination : FSM::State {};
struct SubState1   : FSM::State {};
struct SubState2   : FSM::State {};

FSM::Instance fsm;
assert(fsm.isActive<Origin>());

fsm.changeTo<Destination>();
assert(fsm.isActive<Destination>());
assert(fsm.isActive<SubState1>());
```

---

## Transition Interface

[hfsm.dev](https://hfsm.dev) allows **transitions** to be called both from the outside of the FSM, and from within the state of an FSM.

### External Transition Interface

All available **transitions** are available on the ```FSM::Instance``` object:

```cpp
using M = hfsm2::Machine;

using FSM = M::PeerRoot<
                struct State_1,
                struct State_2
            >;

struct State_1 : FSM::State {};
struct State_2 : FSM::State {};

FSM::Instance fsm;
fsm.changeTo<Destination>(); // external transition
```

### Internal Transition Interface

All available **transitions** are also available on the ```M::*Control``` objects:

```cpp
using M = hfsm2::Machine;

using FSM = M::PeerRoot<
                struct State_1,
                struct State_2
            >;

struct State_1 : FSM::State {};

struct State_2
    : FSM::State
{
    void update(FullControl& control) {
        control.changeTo<State_1>(); // internal transition
    }
};
```

---

## Transition Types

[hfsm.dev](https://hfsm.dev) supports 4 **transition** types:

* ```changeTo()``` - default transition
* ```restart()```
* ```resume()``` 
* ```utilize()```

And 3 **region** types:

* ```Composite```
* ```Resumable```
* ```Utilitarian```

### Default Transition

The way the **default transition** (```changeTo<>()```) works depends on the **region** type:

| region type | meaning of ```changeTo<>()``` |
| - | - |
| ```Composite```   | ```restart()``` |
| ```Resumable```   | ```resume()```  |
| ```Utilitarian``` | ```utilize()``` |

The way the **non-default transitions** (```restart()```, ```resume()``` and ```utilize()```) work does not depend on the **region** type.

### 'Restart' Transition

Calling ```restart()``` into a **region** of any type will activate the **initial state**:

```cpp
using M = hfsm2::Machine;

using FSM = M::PeerRoot<
                struct State,
                M::Composite<struct Composite,
                    struct Initial,
                    struct Secondary
                >
            >;

struct State     : FSM::State {};
struct Composite : FSM::State {};
struct Initial   : FSM::State {};
struct Secondary : FSM::State {};

FSM::Instance fsm;

fsm.changeTo<Composite>();
assert(fsm.isActive<Initial>());
```

### 'Resume' Transition

Calling ```resume()``` into a **region** of any type will activate the **initial sub-state** the first time a region is activated.

Resuming a previously activated **region** will activate the previously active **sub-state**:

```cpp
using M = hfsm2::Machine;

using FSM = M::PeerRoot<
                struct State,
                M::Composite<struct Composite,
                    struct Initial,
                    struct Secondary
                >
            >;

struct State     : FSM::State {};
struct Composite : FSM::State {};
struct Initial   : FSM::State {};
struct Secondary : FSM::State {};

FSM::Instance fsm;

fsm.changeTo<Secondary>();
assert(fsm.isActive<Initial>());

fsm.changeTo<State>();

fsm.resume<Composite>();
assert(fsm.isActive<Secondary>());

fsm.restart<Composite>();
assert(fsm.isActive<Initial>());
```

### 'Utility' Transition

Calling ```utilize()``` into a **region** of any type will:

* for every **sub-state** query its **Expected Utility Score** by calling ```utility()``` method on them, recursively through the entier hierarchy below.
* activate the **sub-state** with the highest **utility** score

```cpp
    using M = hfsm2::Machine;

    using FSM = M::PeerRoot<
                    struct State,
                    M::Composite<struct Region,
                        struct LowRated,
                        struct HighRated
                    >
                >;

    struct State     : FSM::State {};
    struct Region    : FSM::State {};

    struct LowRated
        : FSM::State
    {
        float utility(const Control&) {
            return 0.5f;
        }
    };

    struct HighRated
        : FSM::State
    {
        float utility(const Control&) {
            return 2.0f;
        }
    };

    FSM::Instance fsm;

    fsm.utilize<Region>();
    assert(fsm.isActive<HighRated>());
```

---

## FSM Initialization

Upon initialization, [hfsm.dev](https://hfsm.dev) performs **default transition** into the root region.