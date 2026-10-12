# Technical Overview — Conquer The Stars

A Unity/C# turn-based RPG combining tactical decisions with timed attacks and reactive dodge/block mechanics, inspired by Clair Obscur: Expedition 33. The turn-stealing rules are an independent implementation inspired by that play experience.

Personal implementation includes combat, state machines, weighted enemy targeting, pooling, inventory/equipment, and UI integration. FSM and pooling were informed by learning references; save/load was adapted from reference material. See [asset credits](THIRD_PARTY_ASSETS.md) for third-party content.

## Architecture

Battle and actor state machines were separated from the beginning: battle states organize the flow of a turn, while actor states handle individual actions and animation.

| Component | Responsibility |
|---|---|
| `BattleStateMachine` | Setup, selection, execution, turn resolution, and results |
| Player/enemy actor FSMs | Attack, hit reactions, defense, and death |
| `TurnOrderService` | Speed-based ordering, queue operations, and turn stealing |
| `EnemyEvaluation` | Target scoring using configurable HP, threat, and defense weights |
| `PlayerTeam` | Progression, inventory quantities, equipment slots, and save-data conversion |
| `ObjectPoolingManagers` | Enum-keyed pools, instance reuse, and return parenting |
| `SaveManagers` | JSON file persistence |

States follow `Enter → Tick → Exit`. ScriptableObjects configure stats, attacks, items, enemy teams, and AI weights. Battle states still reference concrete actor controllers and UI; this separation organizes responsibilities rather than fully decoupling the systems.

## Turn Order & Enemy Targeting

The initial queue is sorted by speed. After an action, the acting character is re-enqueued, deaths are resolved, and turn stealing is checked. Actors above the initial average speed receive a chance based on luck and their speed advantage; the first successful candidate in queue order moves to the front.

Enemy AI selects the highest-scoring living target using a weighted combination of missing-health ratio, recorded damage relative to attack, and defense. Weights were initially chosen by intuition and adjusted through play experience and references. They remain tuning parameters rather than an optimal strategy.

## Technical Challenges

### Pool Identity & UI Lifetime

Pooled UI tiles can be reparented into a scene and destroyed with it unless explicitly returned. Pools use `PooledObjectId` instead of object-name parsing, with mappings for instance stacks, prefabs, and pool parents.

`Release()` deactivates the object, restores its pool parent, and returns it to the stack. Inventory/equipment UI release their tiles on disable, and `PooledObject` guards repeated release calls during the same activation. Callers still own cleanup; the pool does not automatically recover objects destroyed during scene unloading.

### Combat Completion & Event Lifetime

Previous completion checks required animation normalized time to fall within `0.9–1.0`, which a sampled frame could skip. Attack/item states now use a lower-bound check and a one-time guard. Item effects are applied before completion is signaled; battle execution states observe `IsFinished` before resolving the turn.

Execution states subscribe to damage/input events in `Enter()` and unsubscribe in `Exit()`, retaining references to the subscribed sources. Battle teardown exits the active battle state before returning actors to the pool. Animation tags and transitions must still be configured correctly.

### Equipment & Save Consistency

`TryEquip()` validates the player, slot, and quantity. Equipping the same item changes nothing; replacing an item consumes the new item and returns the old one. `TryUnequip()` returns the item held by the selected slot, then clears that slot.

Save data stores inventory quantities and equipped slots separately using item types and player IDs. Restoration resolves definitions from the item catalog rather than the mutable inventory. Empty slots use `ItemAttachType.None`, and restoring slots does not replay equip operations or consume inventory again.

## Persistence

`SaveData` stores checkpoint position, progression, completed battles, consumables, equipment inventory, and equipped slots. `SaveManagers` uses `JsonUtility` and writes `CTS.json` under `Application.persistentDataPath`.

An existing save is copied to a backup before overwrite. Automatic backup recovery and atomic file replacement are not implemented.

## Code Reading Guide

1. [BattleStateMachine.cs](<Assets/Scripts/Pattern/State Machine/Battle/BattleStateMachine.cs>) — orchestration and teardown.
2. [PlayerExecutionState.cs](<Assets/Scripts/Pattern/State Machine/Battle/Main/PlayerExecutionState.cs>) — damage handling and event lifetime.
3. [ObjectPoolingManagers.cs](<Assets/Scripts/Pattern/Object Pooling/ObjectPoolingManagers.cs>) — pool identity and parenting.
4. [PlayerTeam.cs](Assets/Scripts/Fight/Player/PlayerTeam.cs) — equipment mutation and restoration.
5. [EnemyEvaluation.cs](Assets/Scripts/Fight/Enemy/EnemyEvaluation.cs) — weighted target scoring.
