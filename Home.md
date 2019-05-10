# [hfsm.dev](https://hfsm.dev) API Cheat Sheet

## Globals

### ```Machine``` and ```MachineT<>```

Using default settings:

```cpp
using M = hfsm2::Machine;
```

Customizable version:

```cpp
using M = hfsm2::MachineT<
              TContext,                // data shared between states and external code
              Config<>,                // optional: config, see below
              TPayload                 // optional: transition payload
          >;
```

### ```Config<>```

```cpp
hfsm2::Config<
    TUtility,                          // optional: customizable Expected Utility Value type (default: float)
    NMaxPlanTasks,                     // optional: max number of plans' entries across the entire FSM
                                       //                   (default: 2x number of sub-states in all regions)
    NMaxSubstitutions = 4              // optional: max number of guard substitutions
>
```

## Regions

Abbreviations:
* H => Head
* SS => SubStates 

| Type | Root | Headless Root | Region | Headless Region | 
| - | - | - | - | - |
| Composite | ```M::Root<H, SS>``` | ```M::PeerRoot<SS>``` | ```M::Composite<H, SS>``` | ```M::CompositePeers<SS>``` |
| Resumable | ```M::ResumableRoot<H, SS>``` | ```M::ResumablePeerRoot<SS>``` | ```M::Resumable<H, SS>``` | ```M::ResumablePeers<SS>``` |
| Utilitarian | ```M::UtilitarianRoot<H, SS>``` | ```M::UtilitarianPeerRoot<SS>``` | ```M::Utilitarian<H, SS>``` | ```M::UtilitarianPeers<SS>``` |
| Orthogonal | ```M::OrthogonalRoot<H, SS>``` | ```M::OrthogonalPeerRoot<SS>``` | ```M::Orthogonal<H, SS>``` | ```M::OrthogonalPeers<SS>``` |

### FSM Stucture Declaration

```cpp
#define S(s) struct s

using FSM = M::Root<S(..),
               ..
            >;

#undef S
```

### ```Root<>``` (a.k.a. 'public FSM') API

| Group | Methods | |
| - | - | - |
| Inspect Structure | ```StateID stateId<TState>()```<br>```RegionID regionId<TRegion>()``` |
| Query State Activity | ```bool isActive<TState>()```<br>```bool isResumable<TState>()```<br>```bool isScheduled<TState>()``` | ```bool isActive(StateID)```<br>```bool isResumable(StateID)```<br>```bool isScheduled(StateID)``` |
| Initiate Transitions | ```void changeTo<TState>()```<br>```void restart<TState>()```<br>```void resume<TState>()```<br>```void utilize<TState>()```<br>```void schedule<TState>()``` | ```void changeTo(StateID)```<br>```void restart(StateID)```<br>```void resume(StateID)```<br>```void utilize(StateID)```<br>```void schedule(StateID)``` |
| Initiate Transitions with Payloads | ```void changeTo<TState>(const Payload&)```<br>```void restart<TState>(const Payload&)```<br>```void resume<TState>(const Payload&)```<br>```void utilize<TState>(const Payload&)```<br>```void schedule<TState>(const Payload&)``` | ```void changeTo(StateID, const Payload&)```<br>```void restart(StateID, const Payload&)```<br>```void resume(StateID, const Payload&)```<br>```void utilize(StateID, const Payload&)```<br>```void schedule(StateID, const Payload&)``` |
| Operations on Payloads | ```void resetStateData<TState>()```<br>```void setStateData<TState>(const Payload&)```<br>```bool isStateDataSet<TState>() const```<br>```const Payload* getStateData<TState>() const``` | ```void resetStateData(StateID)```<br>```void setStateData(StateID, const Payload&)```<br>```bool isStateDataSet(StateID) const```<br>```const Payload* getStateData(StateID) const``` |
| Debug API | ```const MachineStructure& structure() const```<br>```const MachineActivity& activity()  const``` | |
| Logger API | ```void attachLogger(LoggerInterface* const)``` | |

## States

### Overridable ```M::State``` Methods

| Group | Methods |
| - | - |
| Pre-Conditions | ```Config::Utility utility(const Control&)``` |
| Guards | ```void entryGuard(GuardControl&)```<br>```void exitGuard(GuardControl&)``` |
| Transition Events | ```void enter(PlanControl&)```<br>```void exit(PlanControl&)``` |
| Periodic Updates | ```void update(FullControl&)``` |
| Event Reactions | ```void react(const TEvent&, FullControl&)``` |
| Plan Events | ```void planSucceeded(FullControl&)```<br>```void planFailed(FullControl&)``` |

### Additional Overridable Region Head ```M::State``` Methods

| Group | Methods |
| - | - |
| Plan Events | ```void planSucceeded(FullControl&)```<br>```void planFailed(FullControl&)``` |

## State Bases

Default:

```cpp
struct UserState
    : FSM::State
{}
```

Inject shared code (see Injections below for more details)

```cpp
struct UserState
    : FSM::StateT<TInjection1, TInjection2>
{}
```

## Injections

```cpp
struct UserInjection
    : FSM::Bare
{}
```

### Overridable Injection Methods

| Group | Methods |
| - | - |
| Guards | ```void preEntryGuard(Context&)```<br>```void preExitGuard(Context&)``` |
| Bounds | ```void preEnter(Context&)```<br>```void postExit(Context&)``` |
| Periodic Updates | ```void preUpdate(Context&)``` |
| Event Reactions | ```void preReact(const TEvent&, Context&)``` |

## Controls

### Control Inheritance Graph

```GuardControl``` -> ```FullControl``` -> ```PlanControl``` -> ```Control```

### Functional Overview

| Type | Additional Functionality |
| - | - |
| ```Control``` | Inspect |
| ```PlanControl``` | Modify plans |
| ```FullControl``` | Issue transitions<br>Succeed and fail plans |
| ```GuardControl``` | Cancel in-flight transitions |

### ```Control``` Interface

Used in:

* ```M::State::utility(Control&)```

| Group | Methods | |
| - | - | - |
| Inspect Structure | ```StateID stateId<TState>()```<br>```RegionID regionId<TRegion>()``` |
| Access Context | ```Context& _()```<br>```Context& context()``` |
| Query State Activity | ```bool isActive<TState>()```<br>```bool isResumable<TState>()```<br>```bool isScheduled<TState>()``` | ```bool isActive(StateID)```<br>```bool isResumable(StateID)```<br>```bool isScheduled(StateID)``` |
| Inspect Own Plan | ```ConstPlan plan()```
| Inspect Plans | ```ConstPlan plan<TRegion>()``` | ```ConstPlan plan(RegionID)```

### Additional ```PlanControl``` Interface

Used in:

* ```void enter(PlanControl&)```
* ```void exit(PlanControl&)```

| Group | Methods | |
| - | - | - |
| Modify Own Plan | ```Plan plan()``` |
| Modify Plans | ```Plan plan<TRegion>()``` | ```Plan plan(RegionID)``` |

### Additional ```FullControl``` Interface

Used in:

* ```void update(FullControl&)```
* ```void react(const TEvent&, FullControl&)```
* ```void planSucceeded(FullControl&)```
* ```void planFailed(FullControl&)```

| Group | Methods | |
| - | - | - |
| Initiate Transitions | ```void changeTo<TState>()```<br>```void restart<TState>()```<br>```void resume<TState>()```<br>```void utilize<TState>()```<br>```void schedule<TState>()``` | ```void changeTo(StateID)```<br>```void restart(StateID)```<br>```void resume(StateID)```<br>```void utilize(StateID)```<br>```void schedule(StateID)``` |
| Succeed / Fail Plans | ```void succeed()```<br>```void fail()``` |

### Additional ```GuardControl``` Interface

Used in:

* ```void entryGuard(GuardControl&)```
* ```void exitGuard(GuardControl&)```

| Group | Methods |
| - | - |
| Cancel In-Flight Transitions | ```void cancel()``` |

## Plans

### ```ConstPlan``` Interface

| Group | Methods | |
| - | - | - |
| Inspect Structure | ```StateID stateId<TState>()```<br>```RegionID regionId<TRegion>()``` |
| Validity | ```explicit operator bool() const``` |

### ```Plan``` Interface

| Group | Methods | |
| - | - | - |
| Clear | ```void clear()``` | |
| Append Transition | ```void add<TOrigin, TDestination>()``` | ```void add(StateID origin, StateID destination)``` |
| Remove Transition by Index | ```void remove(LongIndex)``` | |