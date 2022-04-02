# Globals

## ```Machine``` and ```MachineT<>```

Using default settings:

```cpp
using M = hfsm2::Machine;
```

Customizable version:

```cpp
using M = hfsm2::MachineT<
              Config<...>,		// Configuration template, see below
          >;
```

## ```Config<>```

```cpp
hfsm2::Config                	// All the following are optional:
    ::ContextT<T>            	// Context, data shared between states and external code
    ::RankT<T>                	// Rank type, for weighted-random utility selector (default: int8_t)
    ::UtilityT<T>            	// Expected Utility Value type (default: float)
    ::RandomT<T>            	// PRNG for ranked weighted-random utility selector
                            	//       (default: XoShiRo256Plus (64bit), XoShiRo128Plus (64bit))
    ::PayloadT<T>            	// Transition payload type
    ::SubstitutionLimitN<N>    	// Max number of transition substitutions in guards (default: 4)
    ::TaskCapacityN<>        	// Max number of tasks in all plans (default: 2x sub-state count)
```

# Regions

Default Versions:

| Type | Root | Region | 
| - | - | - |
| Composite | ```M::Root<THead, TStates>``` | ```M::Composite<THead, TStates>``` |
| Resumable | ```M::ResumableRoot<THead, TStates>``` | ```M::Resumable<THead, TStates>``` |
| Utilitarian | ```M::UtilitarianRoot<THead, TStates>``` | ```M::Utilitarian<THead, TStates>``` |
| Random | ```M::RandomRoot<THead, TStates>``` | ```M::Random<THead, TStates>``` |
| Orthogonal | ```M::OrthogonalRoot<THead, TStates>``` | ```M::Orthogonal<THead, TStates>``` |

Headless Versions:

| Type | Headless Root | Headless Region | 
| - | - | - |
| Composite | ```M::PeerRoot<TStates>``` | ```M::CompositePeers<TStates>``` |
| Resumable | ```M::ResumablePeerRoot<TStates>``` | ```M::ResumablePeers<TStates>``` |
| Utilitarian | ```M::UtilitarianPeerRoot<TStates>``` | ```M::UtilitarianPeers<TStates>``` |
| Random | ```M::RandomPeerRoot<TStates>``` | ```M::RandomPeers<TStates>``` |
| Orthogonal | ```M::OrthogonalPeerRoot<TStates>``` | ```M::OrthogonalPeers<TStates>``` |

## FSM Stucture Declaration

```cpp
#define S(s) struct s

using FSM = M::Root<S(..),
               ..
            >;

#undef S
```

## ```Root<>``` (a.k.a. 'public FSM') API

| Group | Methods | |
| - | - | - |
| Inspect<br>Structure | ```StateID stateId<TState>()```<br>```RegionID regionId<TRegion>()``` |
| Query<br>State<br>Activity | ```bool isActive<TState>()```<br>```bool isResumable<TState>()```<br>```bool isScheduled<TState>()``` | ```bool isActive(StateID)```<br>```bool isResumable(StateID)```<br>```bool isScheduled(StateID)``` |
| Initiate<br>Transitions | ```void changeTo<TState>()```<br>```void restart<TState>()```<br>```void resume<TState>()```<br>```void utilize<TState>()```<br>```void randomize<TState>()```<br>```void schedule<TState>()``` | ```void changeTo(StateID)```<br>```void restart(StateID)```<br>```void resume(StateID)```<br>```void utilize(StateID)```<br>```void randomize(StateID)```<br>```void schedule(StateID)``` |
| Initiate<br>Transitions<br>with<br>Payloads | ```void changeTo<TState>(Payload&)```<br>```void restart<TState>(Payload&)```<br>```void resume<TState>(Payload&)```<br>```void utilize<TState>(Payload&)```<br>```void randomize<TState>(Payload&)```<br>```void schedule<TState>(Payload&)``` | ```void changeTo(StateID, Payload&)```<br>```void restart(StateID, Payload&)```<br>```void resume(StateID, Payload&)```<br>```void utilize(StateID, Payload&)```<br>```void randomize(StateID, Payload&)```<br>```void schedule(StateID, Payload&)``` |
| Operations<br>on Payloads | ```void resetStateData<TState>()```<br>```void setStateData<TState>(Payload&)```<br>```bool isStateDataSet<TState>()```<br>```Payload* getStateData<TState>()``` | ```void resetStateData(StateID)```<br>```void setStateData(StateID, Payload&)```<br>```bool isStateDataSet(StateID)```<br>```Payload* getStateData(StateID)``` |
| Debug API | ```const MachineStructure& structure()```<br>```const MachineActivity& activity()``` | |
| Logger API | ```void attachLogger(LoggerInterface*)``` | |

# States

## Overridable ```M::State``` Methods

| Group | Methods |
| - | - |
| Pre-Conditions | ```Config::Utility utility(const Control&)``` |
| Guards | ```void entryGuard(GuardControl&)```<br>```void exitGuard(GuardControl&)``` |
| Transition Events | ```void enter(PlanControl&)```<br>```void exit(PlanControl&)``` |
| Periodic Updates | ```void update(FullControl&)``` |
| Event Reactions | ```void react(const TEvent&, FullControl&)``` |
| Plan Events | ```void planSucceeded(FullControl&)```<br>```void planFailed(FullControl&)``` |

## Additional Overridable Region Head ```M::State``` Methods

| Group | Methods |
| - | - |
| Plan Events | ```void planSucceeded(FullControl&)```<br>```void planFailed(FullControl&)``` |

# State Bases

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

# Injections

```cpp
struct UserInjection
    : FSM::Bare
{}
```

## Overridable Injection Methods

| Group | Methods |
| - | - |
| Guards | ```void preEntryGuard(Context&)```<br>```void preExitGuard(Context&)``` |
| Bounds | ```void preEnter(Context&)```<br>```void postExit(Context&)``` |
| Periodic Updates | ```void preUpdate(Context&)``` |
| Event Reactions | ```void preReact(const TEvent&, Context&)``` |

# Controls

## Control Inheritance Graph

```GuardControl``` -> ```FullControl``` -> ```PlanControl``` -> ```Control```

## Functional Overview

| Type | Additional Functionality |
| - | - |
| ```Control``` | Inspect |
| ```PlanControl``` | Modify plans |
| ```FullControl``` | Issue transitions<br>Succeed and fail plans |
| ```GuardControl``` | Cancel in-flight transitions |

## ```Control``` Interface

Used in:

* ```M::State::utility(Control&)```

| Group | Methods | |
| - | - | - |
| Inspect Structure | ```StateID stateId<TState>()```<br>```RegionID regionId<TRegion>()``` |
| Access Context | ```Context& _()```<br>```Context& context()``` |
| Query State Activity | ```bool isActive<TState>()```<br>```bool isResumable<TState>()```<br>```bool isScheduled<TState>()``` | ```bool isActive(StateID)```<br>```bool isResumable(StateID)```<br>```bool isScheduled(StateID)``` |
| Inspect Own Plan | ```ConstPlan plan()```
| Inspect Plans | ```ConstPlan plan<TRegion>()``` | ```ConstPlan plan(RegionID)```

## Additional ```PlanControl``` Interface

Used in:

* ```void enter(PlanControl&)```
* ```void exit(PlanControl&)```

| Group | Methods | |
| - | - | - |
| Modify Own Plan | ```Plan plan()``` |
| Modify Plans | ```Plan plan<TRegion>()``` | ```Plan plan(RegionID)``` |

## Additional ```FullControl``` Interface

Used in:

* ```void update(FullControl&)```
* ```void react(const TEvent&, FullControl&)```
* ```void planSucceeded(FullControl&)```
* ```void planFailed(FullControl&)```

| Group | Methods | |
| - | - | - |
| Initiate Transitions | ```void changeTo<TState>()```<br>```void restart<TState>()```<br>```void resume<TState>()```<br>```void utilize<TState>()```<br>```void randomize<TState>()```<br>```void schedule<TState>()``` | ```void changeTo(StateID)```<br>```void restart(StateID)```<br>```void resume(StateID)```<br>```void utilize(StateID)```<br>```void randomize(StateID)```<br>```void schedule(StateID)``` |
| Succeed / Fail Plans | ```void succeed()```<br>```void fail()``` |

## Additional ```GuardControl``` Interface

Used in:

* ```void entryGuard(GuardControl&)```
* ```void exitGuard(GuardControl&)```

| Group | Methods |
| - | - |
| Cancel In-Flight Transitions | ```void cancel()``` |

# Plans

## ```ConstPlan``` Interface

| Group | Methods |
| - | - |
| Inspect Structure | ```StateID stateId<TState>()```<br>```RegionID regionId<TRegion>()``` |
| Validity | ```explicit operator bool()``` |

## ```Plan``` Interface

| Group | Methods | |
| - | - | - |
| Clear | ```void clear()``` | |
| Append<br>Transition | ```void add<TOrigin, TDestination>()``` | ```void add(StateID, StateID)``` |
| Remove<br>Transition | ```void remove(LongIndex)``` | |