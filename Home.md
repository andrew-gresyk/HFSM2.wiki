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
              TContext,     // data shared between states and external code
              Config<>,     // optional: config, see below
              TPayload      // optional: transition payload
          >;
```

### ```Config<>```

```cpp
hfsm2::Config<
    TUtility,               // optional: customizable Expected Utility Value type (default: float)
    NMaxPlanTasks,          // optional: max number of plans' entries across the entire FSM
                            //                   (default: 2x number of sub-states in all regions)
    NMaxSubstitutions = 4   // optional: max number of guard substitutions
>
```

## Regions

Default Versions:

| Type | Root | Region | 
| - | - | - |
| Composite | ```M::Root<THead, TStates>``` | ```M::Composite<THead, TStates>``` |
| Resumable | ```M::ResumableRoot<THead, TStates>``` | ```M::Resumable<THead, TStates>``` |
| Utilitarian | ```M::UtilitarianRoot<THead, TStates>``` | ```M::Utilitarian<THead, TStates>``` |
| Orthogonal | ```M::OrthogonalRoot<THead, TStates>``` | ```M::Orthogonal<THead, TStates>``` |

Headless Versions:

| Type | Headless Root | Headless Region | 
| - | - | - |
| Composite | ```M::PeerRoot<TStates>``` | ```M::CompositePeers<TStates>``` |
| Resumable | ```M::ResumablePeerRoot<TStates>``` | ```M::ResumablePeers<TStates>``` |
| Utilitarian | ```M::UtilitarianPeerRoot<TStates>``` | ```M::UtilitarianPeers<TStates>``` |
| Orthogonal | ```M::OrthogonalPeerRoot<TStates>``` | ```M::OrthogonalPeers<TStates>``` |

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
| Inspect<br>Structure | ```StateID stateId<TState>()```<br>```RegionID regionId<TRegion>()``` |
| Query<br>State<br>Activity | ```bool isActive<TState>()```<br>```bool isResumable<TState>()```<br>```bool isScheduled<TState>()``` | ```bool isActive(StateID)```<br>```bool isResumable(StateID)```<br>```bool isScheduled(StateID)``` |
| Initiate<br>Transitions | ```void changeTo<TState>()```<br>```void restart<TState>()```<br>```void resume<TState>()```<br>```void utilize<TState>()```<br>```void schedule<TState>()``` | ```void changeTo(StateID)```<br>```void restart(StateID)```<br>```void resume(StateID)```<br>```void utilize(StateID)```<br>```void schedule(StateID)``` |
| Initiate<br>Transitions<br>with<br>Payloads | ```void changeTo<TState>(Payload&)```<br>```void restart<TState>(Payload&)```<br>```void resume<TState>(Payload&)```<br>```void utilize<TState>(Payload&)```<br>```void schedule<TState>(Payload&)``` | ```void changeTo(StateID, Payload&)```<br>```void restart(StateID, Payload&)```<br>```void resume(StateID, Payload&)```<br>```void utilize(StateID, Payload&)```<br>```void schedule(StateID, Payload&)``` |
| Operations<br>on Payloads | ```void resetStateData<TState>()```<br>```void setStateData<TState>(Payload&)```<br>```bool isStateDataSet<TState>()```<br>```Payload* getStateData<TState>()``` | ```void resetStateData(StateID)```<br>```void setStateData(StateID, Payload&)```<br>```bool isStateDataSet(StateID)```<br>```Payload* getStateData(StateID)``` |
| Debug API | ```const MachineStructure& structure()```<br>```const MachineActivity& activity()``` | |
| Logger API | ```void attachLogger(LoggerInterface*)``` | |

## States

### Overridable ```M::State``` Methods

| Group | Methods |
| - | - |
| Guards | ```void entryGuard(GuardControl&)```<br>```void exitGuard(GuardControl&)``` |
| Transition Events | ```void enter(PlanControl&)```<br>```void reenter(PlanControl&)```<br>```void exit(PlanControl&)``` |
| Periodic Updates | ```void update(FullControl&)``` |
| Event Reactions | ```void react(const TEvent&, FullControl&)``` |

### Additional Overridable Region Head ```M::State``` Methods

| Group | Methods |
| - | - |
| Utility Query | ```Config::Utility utility(const Control&)``` |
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
    : FSM::Injection
{}
```

### Overridable Injection Methods

| Group | Methods |
| - | - |
| Guards | ```void preEntryGuard(Context&)```<br>```void preExitGuard(Context&)``` |
| Bounds | ```void preEnter(Context&)```<br>```void preReenter(Context&)```<br>```void postExit(Context&)``` |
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

* ```void State::enter(PlanControl&)```
* ```void State::reenter(PlanControl&)```
* ```void State::exit(PlanControl&)```

| Group | Methods | |
| - | - | - |
| Modify Own Plan | ```Plan plan()``` |
| Modify Plans | ```Plan plan<TRegion>()``` | ```Plan plan(RegionID)``` |

### Additional ```FullControl``` Interface

Used in:

* ```void State::update(FullControl&)```
* ```void State::react(const TEvent&, FullControl&)```
* ```void State::planSucceeded(FullControl&)```
* ```void State::planFailed(FullControl&)```

| Group | Methods | |
| - | - | - |
| Initiate Transitions | ```void changeTo<TState>()```<br>```void restart<TState>()```<br>```void resume<TState>()```<br>```void utilize<TState>()```<br>```void schedule<TState>()``` | ```void changeTo(StateID)```<br>```void restart(StateID)```<br>```void resume(StateID)```<br>```void utilize(StateID)```<br>```void schedule(StateID)``` |
| Succeed / Fail Plans | ```void succeed()```<br>```void fail()``` |

### Additional ```GuardControl``` Interface

Used in:

* ```void State::entryGuard(GuardControl&)```
* ```void State::exitGuard(GuardControl&)```

| Group | Methods | |
| - | - | - |
| Query State Changes | ```bool isPendingChange<TState>()```<br>```bool isPendingEnter<TState>()```<br>```bool isPendingExit<TState>()``` | ```bool isPendingChange(StateID)```<br>```bool isPendingEnter(StateID)```<br>```bool isPendingExit(StateID)``` |
| Query In-Flight Transitions | ```Requests& pendingTransitions()``` | |
| Cancel In-Flight Transitions | ```void cancelPendingTransitions()``` | |

## Plans

### ```ConstPlan``` Interface

| Group | Methods |
| - | - |
| Inspect Structure | ```StateID stateId<TState>()```<br>```RegionID regionId<TRegion>()``` |
| Validity | ```explicit operator bool()``` |

### ```Plan``` Interface

| Group | Methods | |
| - | - | - |
| Clear | ```void clear()``` | |
| Remove<br>Transition | ```void remove(LongIndex)``` | |

### ```Plan``` Transition Interface

Queue a transition to ```destination``` state once ```origin``` state invokes ```succeed()```.

| Group | Methods | | |
| - | - | - | - |
| Change | ```TaskIndex change<TOrigin, TDestination>()``` | ```TaskIndex change<TOrigin>(StateID)``` | ```TaskIndex change(StateID, StateID)``` |
| Restart | ```TaskIndex restart<TOrigin, TDestination>()``` | ```TaskIndex restart<TOrigin>(StateID)``` | ```TaskIndex restart(StateID, StateID)``` |
| Resume | ```TaskIndex resume<TOrigin, TDestination>()``` | ```TaskIndex resume<TOrigin>(StateID)``` | ```TaskIndex resume(StateID, StateID)``` |
| Utilize | ```TaskIndex utilize<TOrigin, TDestination>()``` | ```TaskIndex utilize<TOrigin>(StateID)``` | ```TaskIndex utilize(StateID, StateID)``` |
| Schedule | ```TaskIndex schedule<TOrigin, TDestination>()``` | ```TaskIndex schedule<TOrigin>(StateID)``` | ```TaskIndex schedule(StateID, StateID)``` |